# Plan: ingest throughput, model residency, and the Phase 4 + 5 close

Status: awaiting user approval. This file is the plan, not the implementation. Nothing is coded
from it until the user accepts it.

Date: 3 November 2026. Scope, in one plan: the OCR design inefficiency, the remaining
indexing-core efficiency work, and the close of Phase 4 and Phase 5 (including the Epic 6.3 rows
those phases depend on). Implementation is delegated to subagents wave by wave; the parent
reviews, verifies and finalizes.

## 0. Targets

1. **Close Phase 4 and Phase 5.** Every remaining child is listed in Workstream C with a file, a
   branch and a test. A child stays open only with a named blocker. The only human step is 5.2.4's
   seek proof.
2. **Acceptable time, not hours.** The 80-page golden run fails the build if it exceeds
   `GoldenTimeCeiling = 5 minutes`; the three-PDF proof fails at `PdfTimeCeiling = 2 minutes`.
   Per-page render and infer milliseconds are reported in `docs/performance.md`. These are
   failure ceilings that make "hours" impossible, not throughput gates.
3. **No skipped proof.** Every OCR and golden test runs. A test that cannot run fails with a
   message that names the missing input; it does not `Skip`.
4. **Corpus is local, not committed.** The 80 real scan pages are downloaded into
   `artifacts/ocr-golden/` (git-ignored) with a `manifest.csv`. The tests stay in the repo; the
   images do not. `docs/performance.md` records the source URLs and the date fetched.


## Working rules (process fix, binding on this plan)

These exist because the last investigation wasted hours and produced no number. They are part of
the plan, not advice.

1. **One question, one measurement.** A measurement is one command with visible output. Never
   buffer the whole output into a variable and print at the end.
2. **Prove the filter matched.** A timing is invalid unless the run reports `total > 0`. A
   zero-test run at 1.2 s is not a measurement of a test.
3. **Build the TFM you run.** Run the binary from the exact target framework of the project. A
   stale `net10.0` folder next to `net10.0-windows…` is not a fallback.
4. **Never wait on a notification for a number.** Read the run's own output file or stdout.
5. **No suite runs to discover a performance number.** One in-process loop that prints
   per-iteration ms and the phase split.
6. **Every performance claim carries ms or bytes plus the command that produced it.** No claim
   without both.
7. **A contradicted number is corrected in the same message**, not the next one.

## 1. Evidence

### 1.1 What is already fixed (measured)

| Defect | Before | After |
|---|---|---|
| `PlanCore` loop | 5,007 chars: 1,057 MB in 5 s, never returned | 1 patch, `[0,5007)`, 9 ms |
| Token map cap 7,680 | 308,006 chars: 4 patches, largest 56,899 tokens, embed code 4 | 63,006 ends, 31 patches, largest 2,049 tokens, 6,980 ms |
| Store schema per call | 5.27 MB per append at 11,000 rows | constant per append, batched transaction |

### 1.2 What the OCR path does today (code inspection, line numbers)

| Fact | Evidence |
|---|---|
| CPU-only ONNX | `Microsoft.ML.OnnxRuntime` package; `CreateSession` sets no execution provider — `OnnxOcrEngine.cs:383-404` |
| 4-thread cap | `options.IntraOpNumThreads = Math.Clamp(cores / 2, 1, 4)` — `:399` |
| PDF reopened per page at 300 DPI | `RecognizePdf` loops `RenderPdfPage(path, pageNumber)` — `:168-183`; the renderer loads the document every call — `WindowsPdfPageRenderer.cs:26-38` |
| Dual-reader routing | first three lines read by both readers, then the winner reads the rest — `:231-232` |
| One page at a time | sequential `foreach` in `RecognizePdf` |
| OCR pass is synchronous and uncancellable | `IOcrEngine.RunPass(IReadOnlyList<string>)` has no token; `IngestSchedulerRunner.RunOcrPass` calls `engine.RunPass(jobs)` and blocks — `:233-289` |
| Passes fully drain in a fixed order | text → media → OCR, each `while (QueueCount > 0)` — `:45-54` |
| No arbitration with search | search takes `LlamaNativeGate`; OCR is ONNX and never takes it — `LlamaNativeGate.cs` |
| Three sessions per pass, even for one page | `EnsureLoaded` creates detector + English + Arabic, disposed in `finally` — `:372-381`, `:118-127` |

### 1.3 What is **not** a problem, so it is out of scope

- **Embedding batching.** Warm embed is 35-46 ms for ~900 tokens and ~225 ms for a 2,049-token
  patch — linear in tokens, so it is model-bound, not call-overhead-bound. A batch API would not
  pay for itself.
- **Planner boundary scanning.** A 1.33 MB document plans 512 patches in 27 ms. Not a bottleneck.
- **OCR and embeddings both loaded inside one pass.** They are not: each pass opens its model and
  closes it in `finally`. The real gap is search, not the pass order.

## 2. Workstream A — OCR throughput

Target: a page costs its inference, not a document reload, a second reader, or a four-thread
ceiling. Success is measured as render ms, infer ms, and total ms per page on this machine, then
80 pages end to end.

### A1. The port becomes async and cancellable

- `src/Recall.Core/Ports/IOcrEngine.cs` — `Task RunPassAsync(IReadOnlyList<string> paths, CancellationToken cancellationToken);`
- `src/Recall.Core/Ingest/IngestSchedulerRunner.cs` — `IngestPassHooks.RunOcr` becomes
  `Func<IReadOnlyList<string>, IOcrEngine>`; `RunOcrPass` becomes `async Task` and awaits
  `engine.RunPassAsync(jobs, cancellationToken)`; `RunReadyPassesAsync` awaits it.
- Branch: `OperationCanceledException` → re-enqueue every path in the slice and rethrow (existing
  behaviour, now reachable per page instead of per batch).

### A2. The PDF is opened once per document

- `src/Recall.Maui/Platform/Ocr/WindowsPdfPageRenderer.cs` — add
  `public sealed class WindowsPdfDocument : IDisposable` with `static WindowsPdfDocument Open(string path)`
  and `byte[] Render(int pageNumber, double renderScale = 300d / 96d)`. The existing
  `Render(string path, int pageNumber)` stays and delegates through `Open` so callers do not change.
- `src/Recall.Maui/Platform/Ocr/OnnxOcrEngine.cs` — `RecognizePdf` opens once per document, renders
  each page from that handle, disposes in `finally`.
- Failure branch: a page above `PageCount` throws `ArgumentOutOfRangeException` (unchanged).

### A3. GPU execution provider with a CPU fallback

- `src/Recall.Maui/Recall.Maui.csproj` — add `Microsoft.ML.OnnxRuntime.DirectML` for the Windows
  target only.
- `src/Recall.Core/Ocr/OcrExecutionProvider.cs` (new) — `public enum OcrExecutionProvider { Cpu = 0, DirectMl = 1 }`.
- `OnnxOcrEngine.CreateSession` — branch: `RECALL_OCR_EXECUTION_PROVIDER=directml` or the default on
  Windows → `options.AppendExecutionProvider_DML(0)`; on `OnnxRuntimeException` or
  `DllNotFoundException` → retry the same session with CPU and record `Provider = Cpu`.
- `public OcrExecutionProvider Provider { get; private set; }` so a test can assert which path ran.
- Non-Windows heads keep CPU in this plan and are recorded as a follow-up (NNAPI, CoreML).

### A3a. Provider decision, 4 November 2026 (replaces the DirectML-only assumption)

Measured on this machine, outside the repo: `Microsoft.ML.OnnxRuntime.DirectML` stops at **1.24.4**
while the stack is 1.31, so the DML entry point does not exist. `Microsoft.ML.OnnxRuntime.Gpu`
**1.31.1** binds and runs on the RTX A4500: detector **12.5 ms** versus **70.5 ms** on CPU (5.6×,
confirmed by `nvidia-smi` at 81-84% utilisation), but it needs **cuDNN 9**, which is not installed.
`Microsoft.Windows.AI.MachineLearning` 2.1.70 is already in the output and offers DirectML with no
cuDNN and no version conflict.

Order of work, agreed by the user:

1. **Cap the detector input.** `OcrDetectorResize.MaxSide = 4000` feeds a 300 DPI page at ~8.7 MP
   while the model was benchmarked at 0.92 MP. New literal `DetectorMaxSide = 1280` with
   `RECALL_OCR_DETECTOR_SIDE` override; keep it only if every WER test stays green.
2. **Probe Windows ML (DirectML)** with the same isolated harness. If it binds, it becomes the
   Windows default and no cuDNN is ever needed.
3. **Only if 1 and 2 miss the target**: an in-app, opt-in cuDNN 9 download through
   `IModelDownloadService` (pinned URL, SHA-256, resumable, licence shown and accepted once,
   placed under app data, added to the DLL search path, never committed or bundled). CPU stays the
   always-working default and the UI reports the measured speedup.

The runtime ladder for production is `OcrProviderPolicy`: availability, prerequisite probe,
self-test against CPU within `SelfTestTolerance = 1e-3`, a 20-run burst, and GPU kept only when
`gpuMs <= cpuMs / SpeedupThreshold` with `SpeedupThreshold = 1.3`; battery-saver and thermal
throttling skip the GPU; the verdict persists in `ocr-provider.json` keyed by driver and model
hash; `RECALL_OCR_EXECUTION_PROVIDER = auto | cpu | cuda | directml | nnapi | coreml` pins it for
tests, which always run pinned to CPU.

### A4. Thread policy follows the provider

- `CreateSession` branch: GPU provider → `IntraOpNumThreads = 1`, `InterOpNumThreads = 1`; CPU →
  `IntraOpNumThreads = Math.Clamp(cores - 1, 1, 8)`. `RECALL_OCR_INTRA_OP_THREADS` still wins.

### A5. One read per line

- `OnnxOcrEngine` — replace the dual read of the first three lines with a per-line decision:
  `ScriptOf(box)` counts Arabic letters against Latin letters; Arabic majority → Arabic reader,
  otherwise English. Cross-read only when the chosen reader's confidence is below
  `LowConfidence = 0.6`; the higher confidence wins.
- Reading order is unchanged: Arabic lines right to left, Latin left to right, mixed by box x.
- Literals: `LowConfidence = 0.6`, `ArabicLetterShare = 0.5`.

### A6. Bounded parallel pages

- `OnnxOcrEngine.RunPassAsync` — `Parallel.ForEachAsync` over pages with
  `MaxDegreeOfParallelism = OcrPageWorkers` (default `2`, `RECALL_OCR_PAGE_WORKERS` override).
  `InferenceSession.Run` is thread-safe; results go into a `ConcurrentDictionary<int, string>` and
  are joined by page number so reading order is stable.
- Memory: each worker holds one 300 DPI page (~35 MB). The existing memory gate already caps the
  pass; workers are reduced to `1` when `IMemoryBudget.Pressure == Hard`.

### A7. Sessions survive a pass, with idle unload

- `src/Recall.Core/Ocr/OcrSessionSet.cs` — replace the bool shell with the three real
  `InferenceSession`s: `void Load(string directory, OcrExecutionProvider provider, int threads)`,
  `InferenceSession Detector/EnglishReader/ArabicReader`, `bool Loaded`, `Dispose` disposes all
  three. `OnnxOcrEngine` uses it instead of its own fields.
- `OnnxOcrEngine` keeps the sessions between passes and unloads after
  `OcrIdleUnload = TimeSpan.FromMinutes(2)` with no OCR job, or on `Dispose`.

## 3. Workstream B — scheduler and core efficiency

### B1. Search preempts OCR

- `src/Recall.Core/Ingest/IIngestPreemption.cs` (new) —
  `public interface IIngestPreemption { void SearchStarted(); void SearchFinished(); bool IsSearching { get; } }`
  plus `IngestPreemption` implementing it with an `int` counter and a `CancellationTokenSource` that
  is cancelled while a search is in flight.
- `src/Recall.Core/Search/TextSearchService.cs` — `SearchStarted` at entry, `SearchFinished` in
  `finally`.
- `IngestSchedulerRunner.RunOcrPass` — link the pass token with `preemption.Token`; on cancel,
  re-enqueue the remaining paths and return. The text pass does the same between jobs.
- Branch: a search during a text pass cancels after the current chunk, not mid-embed.

### B2. Fair slices instead of full drains

- `IngestSchedulerRunner.RunReadyPassesAsync` — loop over slices with
  `TextSlice = 64`, `MediaSlice = 32`, `OcrSlice = 64`, `PassBudget = 120 s`; each slice opens and
  closes its model in `finally`; the loop repeats while any queue is non-empty and the budget is not
  spent.
- Branch: budget spent → return without cancelling queued jobs (they stay for the next trigger).
- Branch: every queue empty → return.

### B3. One native call for the token map

- `native/recall_embed.c` — `recall_embed_token_ends`: `cap` becomes `n_tokens` instead of
  `min(n_tokens, RECALL_EMBED_MAX_TOKENS)`.
- `src/Recall.Adapters/Embedding/Llama/LlamaTextTokenCounter.cs` — the window loop stays as a
  safety net for a capped library; with the native fix it runs one iteration. No behaviour change
  for callers.
- Why: the current managed loop tokenizes every window twice (count + ends). One native call
  removes the second pass over the document.

### B4. Pass metrics

- `src/Recall.Core/Ingest/IngestPassMetrics.cs` (new) —
  `public readonly record struct IngestPassMetric(IngestModel Model, int Jobs, long OpenMs, long TotalMs);`
  and a `sealed class IngestPassMetrics` holding the last `MetricRingSize = 64` entries with
  `Record(IngestPassMetric)`, `Snapshot()`, `Clear()`.
- `IngestSchedulerRunner` records one metric per slice; `IngestStatusService` exposes `Metrics`.
- Why: "hours" must be impossible to reach without a number that says which pass and which model.

## 4. Workstream C — close Phase 4 and Phase 5

### C1. The corpus is fetched, not committed

- `tools/fetch-ocr-golden.ps1` — add. Fetches 30 Arabic, 30 English, and 20 French/German/Spanish
  validated Wikisource pages (proofread quality 4) with their 300 DPI scan and validated text.
  Writes `artifacts/ocr-golden/<lang>/<slug>-pNN.png` and `<slug>-pNN.gt.txt`, plus
  `artifacts/ocr-golden/manifest.csv` with `path,language,isPhone,mixed,sourceUrl,sha256`. Failure:
  a language below its count writes the missing list and exits non-zero. No silent partial corpus.
- `.gitignore` — edit: add `artifacts/ocr-golden/`.
- `tests/Recall.IntegrationTests/OcrGoldenCatalog.cs` — edit. `Build()` reads `manifest.csv` from
  `RECALL_OCR_GOLDEN` or `artifacts/ocr-golden`; missing corpus throws
  `InvalidOperationException("OCR golden corpus missing at <path>; run tools/fetch-ocr-golden.ps1")`.
  The hard-coded demo file list is deleted. The four existing demo phone captures are added to the
  manifest by the fetch script as `isPhone=true` rows so the phone ceiling still has real photos.
- `tests/Recall.IntegrationTests/OcrGoldenReportTests.cs` — edit. Remove `Skip` from
  `OcrGolden_EightyPages_CerWithinCeiling` and `OcrGolden_Page28_ArabicSlice_CerWithinCleanCeiling`.
  Add `pages.Should().HaveCount(80)`, a stopwatch around the OCR pass with
  `elapsed.Should().BeLessThan(GoldenTimeCeiling)`, and `GoldenTimeCeiling = 5 minutes`. The CER
  ceilings stay `CleanCeiling = 0.05`, `PhoneCeiling = 0.10`.
- `tests/Recall.IntegrationTests/OcrDemoProofTests.cs` — edit. Remove `Skip` from
  `Ocr_ThreeScannedPdfs_SearchHitsGroundTruthWord`; add `PdfTimeCeiling = 2 minutes` around the
  pass. Keep the existing four OCR facts.
- `tests/Recall.UnitTests/NoSkippedOcrProofsTests.cs` — add. Scans the two OCR test files and
  fails if `Skip =` appears; asserts zero occurrences.

### C2. The tasks that become done, and what proves each

| Task | Proof |
|---|---|
| 4.3.2 | `Ocr_ThreeScannedPdfs_SearchHitsGroundTruthWord` runs, hits a ground-truth word, under 2 minutes |
| 4.3.3 | `Ocr_DemoEnglishPage_ReturnsWordsFromPinnedReader`, `Ocr_DemoArabicPage_ReturnsWordsFromPinnedReader`, plus `Ocr_GoldenEnglishReader_ThreePages` and `Ocr_GoldenArabicReader_ThreePages` over the local corpus |
| 4.3.5 | `OcrEngine_Dispose_UnloadsThreeSessions`, `Ocr_NotLoadedDuringAudioEmbed`, and A7's `Sessions_SurvivePass_AndUnloadOnIdle` |
| 6.3.1 | A3 provider matrix, A5 routing tests, A7 `OcrSessionSet` with real sessions, and the existing `OcrPass_LoadsOnce_ForManyPages` |
| 6.3.3 | `OcrGolden_EightyPages_CerWithinCeiling` over the real scans, under 5 minutes, CER within the two ceilings |
| 5.3.1 | `RealPdf_Ingest_WritesChunkSpans` (new): ingests one `pdf_text` demo PDF end to end and asserts `ingest_chunk` rows carry page and char spans, a cut within 1664-2048 tokens, and a sentence-start overlap |
| 5.2.4 | **human step**: open the Windows shell, play one audio card and one video card, confirm the seek lands on the stored start; the plan records the exact script in `docs/features/audio-and-transcripts.md` |

### C3. Progress board

`docs/plan.md` — edit after the tests pass: rows 4.3.2, 4.3.3, 4.3.5, 6.3.1, 6.3.3, 5.2.4, 5.3.1
and the Phase 4, Phase 5, Epic 6.3, and footer percentages, per the all-or-nothing rule. If the
80-page CER fails, 6.3.3 and 4.3.2/4.3.3/4.3.5 stay `partial` and the failing pages are listed.

## 5. Waves

1. **W1** — A1 (async port) + A2 (render once) + B4 (metrics). Records the render/infer split.
2. **W2** — A3 (DirectML) + A4 (threads). Windows only; CPU fallback keeps every test green.
3. **W3** — A5 (single read) + A6 (parallel pages) + A7 (session residency).
4. **W4** — B1 (search preemption) + B2 (fair slices).
5. **W5** — B3 (native token map).
6. **W6** — C1 corpus fetch, catalog rewrite, no skips.
7. **W7** — C2 proofs and C3 progress board.
8. **W8** — the 80-page measurement recorded in `docs/performance.md`.

Each wave ends with: the exact-TFM build, unit + integration + MAUI unit green, and one measured
number recorded. No wave starts before the previous wave's number exists.

## 6. Delegation and verification

Implementation runs through subagents because the parent context is nearly full. The plan is the
only spec they get; they do not design.

- **D1** — W1. Files 1-9 of the manifest. Reports: build result, the render/infer split command and
  its output.
- **D2** — W2 + W3. Files 10-15. Reports: provider fallback test result, ms/page before and after.
- **D3** — W4. Files 16-19. Reports: scheduler test results.
- **D4** — W5 + W6. Files 20-21 plus C1. Reports: corpus counts per language, `manifest.csv` head,
  and the un-skipped test names with their totals.
- **D5** — W7 + W8. Files 22-27. Reports: the 80-page wall clock, the CER table, and the
  `docs/plan.md` diff.

Every subagent brief carries: the plan path, its wave, §Working rules, and the sentence *"If a
file, signature, branch, literal or assertion is missing, stop and report the missing line; do not
choose it."*

The parent verifies, in this order: `dotnet build` of the exact TFM, the three suites with their
totals, the measured numbers against §0, and the diff for scope creep. A wave is accepted only
when its number is in `docs/performance.md` and its tests are green.

## 7. Risks


| Risk | Mitigation |
|---|---|
| DirectML is missing or fails on a device | CPU fallback is the default branch, asserted by a test with a fake provider failure |
| Parallel pages raise peak memory | workers drop to 1 under `Hard`, and the 50% gate still applies |
| Session residency holds ~30 MB ONNX forever | idle unload after 2 minutes, and `Dispose` on shutdown |
| Search preemption causes re-processing | OCR results are persisted per document before the yield; re-enqueued paths skip completed pages |
| Native token-map change regresses the map | the managed window loop stays as the fallback, and the existing coverage test stays |
| Fair slices open models too often | slices are 32-64 jobs; text and OCR sessions are kept warm by A7 |

## 6. Do not invent

- No new project, no new HTTP client, no cloud OCR, no second process.
- No gate on throughput: the numbers in `docs/performance.md` are reported, not enforced as a test.
- No change to the stored width, the OCR model files, their SHAs, or `OcrModelFiles` names.
- No speech-to-text, no Chinese/Hindi reader.
- No new OCR language, no new document type.
- Do not remove the managed token-map window loop in this plan.
- Do not change the 512-patch cap, the 32-token context guard, or the memory ceiling.
- No `BenchmarkDotNet` project for OCR in this plan.

## Expert sign-offs

Direct: performance, maui-platform, vectors-embeddings, dotnet-architect, retrieval-qa

```yaml
- expert: performance
  verdict: approve-with-conditions
  confidence: 78
  checked: "The OCR cost is proven by code, not by a number: CPU-only sessions, a four-thread cap, a PDF reload per page, and a dual read per page — src/Recall.Maui/Platform/Ocr/OnnxOcrEngine.cs:383"
  pushback: "No ms-per-page has been measured yet, so the target in §2 is a direction, not a budget."
  mitigation: "W1 records render and infer ms per page before any optimisation lands."
  concerns:
    - "Embedding and planner cost are already measured and excluded, so the plan does not chase them."
    - "Parallel pages can raise peak memory on the device that already had the RAM defect."
  recommendation: "Land W1 and record the split before W2 and W3."

- expert: maui-platform
  verdict: approve-with-conditions
  confidence: 80
  checked: "The renderer loads the document on every call and the OCR engine renders page by page — src/Recall.Maui/Platform/Ocr/WindowsPdfPageRenderer.cs:26"
  pushback: "DirectML is a Windows-only provider; Android and Apple stay CPU in this plan."
  mitigation: "The CPU fallback is the default branch, and the platform follow-up is named in the ADR."
  concerns:
    - "Session residency holds three ONNX models in memory between passes."
    - "The 300 DPI render is the largest single page cost and is unchanged for the golden corpus."
  recommendation: "Open once per document, unload after two idle minutes, and record the Android and Apple providers as follow-ups."

- expert: vectors-embeddings
  verdict: approve-with-conditions
  confidence: 82
  checked: "OCR text is stored as words on the media row and never re-embedded into items_text, so there is no second embedding stage to balance — src/Recall.Maui/Platform/Ocr/OnnxOcrEngine.cs:185"
  pushback: "Removing the native token-map cap changes a native entry point that the embedder shares."
  mitigation: "The managed window loop stays as a fallback and the coverage test stays green."
  concerns:
    - "No embedding batch API is planned, because the measured cost is linear in tokens."
    - "Search preemption must not cancel mid-embed, only between chunks."
  recommendation: "Keep the native change to the token-map cap only, and gate it behind the existing tests."

- expert: dotnet-architect
  verdict: approve-with-conditions
  confidence: 80
  checked: "The OCR port is synchronous and takes no token, so the runner blocks for a whole pass — src/Recall.Core/Ports/IOcrEngine.cs:5"
  pushback: "Changing the port touches four fakes and every scheduler test."
  mitigation: "The fakes are named in the manifest, and the port change is one method."
  concerns:
    - "Preemption adds a singleton that search and ingest both touch; it must stay in Core."
    - "Fair slices change pass order, which several scheduler tests assert."
  recommendation: "Land the port change with the fake updates in one commit, before preemption."

- expert: nlp
  verdict: approve-with-conditions
  confidence: 85
  checked: "Script routing by Arabic letter share replaces reading every first line twice — src/Recall.Maui/Platform/Ocr/OnnxOcrEngine.cs:231"
  pushback: "A mixed line can be misrouted by a simple letter count."
  mitigation: "The low-confidence cross-read still covers a wrong first choice."
  concerns:
    - "Reading order for mixed lines stays as it is today."
    - "No language is added or removed."
  recommendation: "Keep the 0.6 cross-read and assert it with a low-confidence fixture."

- expert: retrieval-qa
  verdict: approve-with-conditions
  confidence: 84
  checked: "The 80-page gate is skipped and its pages are rendered text, so the close has no real-scan proof — tests/Recall.IntegrationTests/OcrGoldenReportTests.cs:26"
  pushback: "A fetched corpus that is never committed can pass on one machine and fail on another."
  mitigation: "The manifest carries path, language, isPhone, source URL and sha256, and a missing corpus fails with the fetch command named."
  concerns:
    - "The phone ceiling still needs the four real demo photos, which C1 adds to the manifest."
    - "Mixed Arabic and English pages are only as many as the source offers; the manifest counts them."
  recommendation: "Run C1, then the 80-page gate under the 5-minute ceiling before any OCR row is marked done."

- expert: unit-tests
  verdict: approve-with-conditions
  confidence: 80
  checked: "Every new branch has a named test below, including the CPU fallback and the parallel page order — src/Recall.Core/Ingest/IngestSchedulerRunner.cs:45"
  pushback: "Parallel page ordering is the one branch that can pass locally and fail on a single-core device."
  mitigation: "The order assertion joins by page number, not by completion order."
  concerns:
    - "Four fakes implement IOcrEngine and all change shape."
    - "Timing assertions are forbidden; the metrics test asserts counts, not milliseconds."
  recommendation: "Land the fake updates with W1 and assert metrics as counts."

- expert: docs-mkdocs
  verdict: approve-with-conditions
  confidence: 82
  checked: "docs/performance.md now carries measured tables and would go stale the moment the OCR numbers land — docs/performance.md:1"
  pushback: "A provider switch and a residency change need an ADR, not a sentence in a feature page."
  mitigation: "ADR 0017 is in the docs list, with the provider matrix and the idle unload."
  concerns:
    - "The 300 DPI choice must be recorded as a quality decision, not only a cost."
    - "The process rules in this plan belong in the feature page so they survive."
  recommendation: "Write ADR 0017 and update the OCR page in the same commit as W2."

- expert: privacy-local-first
  verdict: approve
  confidence: 95
  checked: "DirectML and NNAPI run locally; no network call is added by this plan — src/Recall.Maui/Platform/Ocr/OnnxOcrEngine.cs:383"
  pushback: "none"
  mitigation: "none"
  concerns:
    - "The GPU provider reads model files that are already on the device."
    - "No telemetry is added for the metrics; they stay in memory."
  recommendation: "none"

- expert: ux-ui
  verdict: out-of-scope
  confidence: 95
  checked: "No screen, copy, or localization changes are named in this plan — docs/plan.md:133"
  pushback: "none"
  mitigation: "none"
  concerns:
    - "A faster OCR pass does not change any label."
  recommendation: "none"

```

## Plan synthesis

Trigger: the user rejected the "hours per test" behaviour and asked for efficient processing, with
OCR on the GPU, one model at a time, and queues that let OCR and embedding take turns.

Blockers: none against the plan. One unknown: no ms-per-page exists yet, and W1 exists to produce it.

Push-backs: `performance` will not accept a target without the split; `maui-platform` keeps Android
and Apple on CPU this plan; `retrieval-qa` notes this plan does not supply the real-scan corpus.

Conditions: W1 lands before W2/W3 so the number is recorded first; the CPU fallback is the default
branch; the managed token-map loop stays; four OCR fakes change in the same commit as the port.

Conflicts: `dotnet-architect` wants the port change alone in one commit; `performance` wants W1 to
include the render-once change because that is where the time is. Resolution: W1 is one commit with
both, and the fakes with it.

Test matrix gaps: no ms assertion anywhere (deliberate), no Android or Apple provider test, no real
scan corpus in this plan.

Recommended plan changes: (1) land W1 first and publish the split; (2) then GPU and threads; (3)
then routing and parallelism; (4) preemption and slices last, because they change scheduler tests.

Left unresolved on purpose: NNAPI and CoreML providers, 300 DPI quality tuning, OCR text
re-embedding (canon says it does not happen), and a benchmark project.

Alternatives: keep the dual read and only add the GPU (cheaper, but leaves 1.5-2x work per page);
keep full drains and only add preemption (simpler, but a text backlog still starves OCR).

Ready for the user: approve or reject. Confidence: design evidence **90** (code facts), the close
path **85** (every child has a proof; 5.2.4 is the one human step), throughput target **not scored**
until W1 produces render/infer ms, plan as a whole **82**.

## Execution manifest

### Files

**W1 — async port, render once, metrics**

1. `src/Recall.Core/Ports/IOcrEngine.cs` — edit: `Task RunPassAsync(IReadOnlyList<string> paths, CancellationToken cancellationToken);` replacing `void RunPass(...)`.
2. `src/Recall.Core/Ingest/IngestSchedulerRunner.cs` — edit: `RunOcr` hook stays `Func<IReadOnlyList<string>, IOcrEngine>`; `RunOcrPass` returns `Task`; `await engine.RunPassAsync(jobs, cancellationToken)`; `RunReadyPassesAsync` awaits it; branch: `OperationCanceledException` re-enqueues every path in the slice and rethrows.
3. `src/Recall.Maui/Platform/Ocr/WindowsPdfPageRenderer.cs` — edit: add `public sealed class WindowsPdfDocument : IDisposable` with `static WindowsPdfDocument Open(string path)`, `int PageCount`, `byte[] Render(int pageNumber, double renderScale = 300d / 96d)`; `Render(string path, int pageNumber)` delegates; failure: `pageNumber < 1` → `ArgumentOutOfRangeException`, `pageNumber > PageCount` → `ArgumentOutOfRangeException`.
4. `src/Recall.Maui/Platform/Ocr/OnnxOcrEngine.cs` — edit: `RecognizePdf` opens one `WindowsPdfDocument`, loops pages, disposes in `finally`; `RunPassAsync` replaces `RunPass` with a per-page `cancellationToken.ThrowIfCancellationRequested()`.
5. `src/Recall.Core/Ingest/IngestPassMetrics.cs` — add: `IngestPassMetric(IngestModel Model, int Jobs, long OpenMs, long TotalMs)`, `IngestPassMetrics` with `MetricRingSize = 64`, `Record`, `Snapshot`, `Clear`.
6. `src/Recall.Core/Ingest/IngestSchedulerRunner.cs` — edit: record one metric per slice (`OpenMs` from a stopwatch around the open hook, `TotalMs` around the slice).
7. `src/Recall.Core/Ingest/IngestStatusService.cs` — edit: `IReadOnlyList<IngestPassMetric> Metrics => metrics.Snapshot();`, ctor gains `IngestPassMetrics metrics`.
8. `tests/Recall.UnitTests/CloseOpenOcrTests.cs`, `tests/Recall.UnitTests/Phase5AudioTests.cs`, `tests/Recall.IntegrationTests/OcrDemoProofTests.cs`, `tests/Recall.Maui.UnitTests/OcrRuntimeTests.cs` — edit every `IOcrEngine` fake to `RunPassAsync`; keep their call counters.
9. `tests/Recall.UnitTests/Phase3WatchTests.cs` — edit scheduler assertions for the awaited OCR pass.

**W2 — provider and threads**

10. `src/Recall.Maui/Recall.Maui.csproj` — edit: `Microsoft.ML.OnnxRuntime.DirectML` package for the Windows target.
11. `src/Recall.Core/Ocr/OcrExecutionProvider.cs` — add: `public enum OcrExecutionProvider { Cpu = 0, DirectMl = 1 }`.
12. `src/Recall.Maui/Platform/Ocr/OnnxOcrEngine.cs` — edit `CreateSession`: provider branch, `AppendExecutionProvider_DML(0)`, CPU retry on failure, `Provider` property; threads branch: GPU → 1, CPU → `Math.Clamp(cores - 1, 1, 8)`; `RECALL_OCR_INTRA_OP_THREADS` still wins.

**W3 — one read, parallel pages, residency**

13. `src/Recall.Maui/Platform/Ocr/OnnxOcrEngine.cs` — edit: per-line script routing (`ArabicLetterShare = 0.5`), cross-read only below `LowConfidence = 0.6`; `Parallel.ForEachAsync` with `OcrPageWorkers` (default 2, `RECALL_OCR_PAGE_WORKERS`), results joined by page number; workers forced to 1 when `IMemoryBudget.Pressure == Hard`.
14. `src/Recall.Core/Ocr/OcrSessionSet.cs` — edit: hold the three `InferenceSession`s, `Load(string directory, OcrExecutionProvider provider, int threads)`, `Loaded`, `Dispose`; remove the bool shell.
15. `src/Recall.Maui/Platform/Ocr/OnnxOcrEngine.cs` — edit: use `OcrSessionSet`; idle unload after `OcrIdleUnload = 2 minutes`.

**W4 — preemption and slices**

16. `src/Recall.Core/Ingest/IIngestPreemption.cs` — add: interface plus `IngestPreemption` with a search counter and a `CancellationTokenSource`.
17. `src/Recall.Core/Search/TextSearchService.cs` — edit: `SearchStarted()` at entry, `SearchFinished()` in `finally`.
18. `src/Recall.Core/Ingest/IngestSchedulerRunner.cs` — edit: `RunReadyPassesAsync` slices `TextSlice = 64`, `MediaSlice = 32`, `OcrSlice = 64`, `PassBudget = 120 s`; link the pass token with `preemption.Token`; on cancel re-enqueue the remaining paths.
19. `src/Recall.Core/DependencyInjection/RecallCoreServiceCollectionExtensions.cs` — edit: register `IIngestPreemption`, `IngestPassMetrics`.

**W5 — native token map**

20. `native/recall_embed.c` — edit `recall_embed_token_ends`: `cap = n_tokens`.
21. `src/Recall.Adapters/Embedding/Llama/LlamaTextTokenCounter.cs` — no functional change; the window loop stays as the fallback.

**W6/W7 — phase close (detail in §4)**

22. `tools/fetch-ocr-golden.ps1` — add. Corpus fetch, manifest, non-zero exit on a short language.
23. `.gitignore` — edit: `artifacts/ocr-golden/`.
24. `tests/Recall.IntegrationTests/OcrGoldenCatalog.cs` — edit: manifest-driven, missing corpus throws.
25. `tests/Recall.IntegrationTests/OcrGoldenReportTests.cs` — edit: no `Skip`, 80-page count, `GoldenTimeCeiling`.
26. `tests/Recall.IntegrationTests/OcrDemoProofTests.cs` — edit: no `Skip` on the 3-PDF proof, `PdfTimeCeiling`.
27. `tests/Recall.UnitTests/NoSkippedOcrProofsTests.cs` — add: fails if `Skip =` appears in the two OCR proof files.
28. `tests/Recall.IntegrationTests/RealPdfPatchTests.cs` — edit: add `RealPdf_Ingest_WritesChunkSpans` (5.3.1).
29. `docs/plan.md` — edit: progress rows and percentages after the proofs pass.

**Docs**

22. `docs/adr/0017-ocr-throughput.md` — add: provider matrix, thread policy, render-once, routing, parallelism, residency, and the measured split.
23. `docs/features/vision-and-ocr.md` — edit: the per-page path, the provider, and the measured numbers.
24. `docs/performance.md` — edit: the render/infer/total table and the 80-page result.
25. `docs/features/ingest-memory-budget.md` — edit: parallel workers reduce to 1 under `Hard`.
26. `docs/code/*.md` — edit: catalog sections for the new and changed types.
27. `mkdocs.yml` — edit: no new page; ADR index line for 0017 in `docs/adr/index.md`.

### Literals

| Literal | Home | Value |
|---|---|---|
| `LowConfidence` | `OnnxOcrEngine` | `0.6` |
| `ArabicLetterShare` | `OnnxOcrEngine` | `0.5` |
| `OcrPageWorkers` | `OnnxOcrEngine` | `2` |
| `OcrIdleUnload` | `OnnxOcrEngine` | `2 minutes` |
| `TextSlice` / `MediaSlice` / `OcrSlice` | `IngestSchedulerRunner` | `64` / `32` / `64` |
| `PassBudget` | `IngestSchedulerRunner` | `120 s` |
| `MetricRingSize` | `IngestPassMetrics` | `64` |
| `RECALL_OCR_INTRA_OP_THREADS` / `RECALL_OCR_EXECUTION_PROVIDER` / `RECALL_OCR_PAGE_WORKERS` | env names | unchanged / new / new |

### Tests

| # | Test | Method and branch | Assertion |
|---|---|---|---|
| 1 | `OcrRuntimeTests.RunPassAsync_CancelledBeforeFirstPage_Throws` | `RunPassAsync` token branch | `OperationCanceledException`; zero sessions opened |
| 2 | `OcrRuntimeTests.RunPassAsync_TextLayerOnly_OpensNoSession` | `ShouldSkipPath` | `Provider` untouched; zero `Load` calls |
| 3 | `OcrRuntimeTests.Render_OpensDocumentOnce_ForManyPages` | `RecognizePdf` open-once branch | `OpenCalls == 1` for three pages |
| 4 | `OcrRuntimeTests.Provider_DefaultsToCpu_WhenDirectMlMissing` | `CreateSession` fallback branch | `Provider == Cpu`; no throw |
| 5 | `OcrRuntimeTests.Threads_GpuProvider_UsesOne` | thread branch | `IntraOpNumThreads == 1` when provider is DirectMl |
| 6 | `OcrRuntimeTests.Threads_CpuProvider_UsesCoresMinusOne` | thread branch | `cores = 8` → `7`, capped at `8` |
| 7 | `OcrRuntimeTests.Route_ArabicLine_UsesArabicReader` | `ScriptOf` Arabic branch | Arabic reader calls `1`, English `0` |
| 8 | `OcrRuntimeTests.Route_LowConfidence_TriesOtherReader` | cross-read branch | both readers called once for that line |
| 9 | `OcrRuntimeTests.Route_ConfidentLine_SkipsOtherReader` | no-cross-read branch | other reader `0` |
| 10 | `OcrRuntimeTests.ParallelPages_JoinInPageOrder` | `Parallel.ForEachAsync` join | joined text order equals page order for 5 pages |
| 11 | `OcrRuntimeTests.ParallelPages_ReduceToOneUnderHard` | memory-pressure branch | worker count `1` when pressure is `Hard` |
| 12 | `OcrRuntimeTests.Sessions_SurvivePass_AndUnloadOnIdle` | residency branch | second pass reuses sessions; idle unload sets `Loaded == false` |
| 13 | `SchedulerTests.TextBacklog_DoesNotStarveOcr` | slice loop | OCR slice runs with 200 text jobs queued |
| 14 | `SchedulerTests.BudgetSpent_LeavesQueuedJobs` | budget branch | queue count unchanged after the budget |
| 15 | `SchedulerTests.SearchCancelsOcr_RequeuesRemaining` | preemption branch | remaining paths re-enqueued; completed page persisted |
| 16 | `SchedulerTests.Metrics_RecordOnePerSlice` | metrics branch | `Metrics.Count == slices`; `Jobs` equals paths processed |
| 17 | `LlamaEmbedTests.TokenEnds_LongText_CoversEveryCharacterDespiteTheNativeCap` | fallback loop (existing) | unchanged, still green |
| 18 | `LlamaEmbedTests.TokenEnds_RealLibrary_OneCall` (integration) | native uncapped branch | `TokenEndsCalls == 1` for a 200 KB document |

### Do not invent

- No throughput gate, no timing assertion, no `BenchmarkDotNet` OCR project.
- No new OCR language, model file, SHA, or directory.
- No change to stored widths, the 512-patch cap, the 32-token guard, or the 50% ceiling.
- No removal of the managed token-map window loop.
- No cloud OCR, no second process, no network call.
- No Android or Apple execution provider in this plan.
- No re-embedding of OCR text into `items_text`.
- No committing the OCR corpus or any page image; it stays under `artifacts/ocr-golden/`.
- No `Skip` on an OCR or golden proof; a missing input fails with the fetch command named.
- No reducing the 80 pages, no changing `CleanCeiling`, `PhoneCeiling`, `GoldenTimeCeiling`, or `PdfTimeCeiling` to make a run pass.

### Docs

| Path | Add or edit | Sentences that change |
|---|---|---|
| `docs/adr/0017-ocr-throughput.md` | add | Provider matrix, thread policy, render-once, routing, parallel pages, residency, measured split |
| `docs/adr/index.md` | edit | One line for ADR 0017 |
| `docs/features/vision-and-ocr.md` | edit | The per-page path, the provider, and the measured numbers |
| `docs/performance.md` | edit | Render/infer/total table and the 80-page result |
| `docs/features/ingest-memory-budget.md` | edit | Parallel workers reduce to one under `Hard` |
| `docs/code/adapters.md`, `docs/code/core-text.md`, `docs/code/maui-host.md` | edit | Catalog sections for the new and changed types |
| `docs/plan.md` | edit | Rows 4.3.2, 4.3.3, 4.3.5, 6.3.1, 6.3.3, 5.2.4, 5.3.1 and the Phase 4, Phase 5, Epic 6.3, and footer percentages |
| `docs/features/audio-and-transcripts.md` | edit | The manual seek script for 5.2.4 and the result |
| `docs/performance.md` | edit | Corpus source URLs, fetch date, the 80-page wall clock, and the CER table |
