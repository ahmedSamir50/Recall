# Plan: OCR path redesign — merge fix, threading, preprocessing, and the Phase 4 close

Status: awaiting user approval. This file is the plan, not the implementation. Nothing is coded
from it until the user accepts it. W1 has a corrected design after implementation found a canon
conflict — see "Canon conflict" below.

Date: 4 November 2026. Scope, in one plan: fix the OCR hot path so Phase 4 can close. Phase 4's
remaining rows — 4.3.2, 4.3.3, 4.3.5 — are gated on task 6.3.3 ("When 6.3.1 and 6.3.3 are `done`,
tasks 4.3.2, 4.3.3, and 4.3.5 are set `done`"). 6.3.1 is `done`. 6.3.3 is `partial` and fails on
both halves of its gate: accuracy (69/84 pages over the CER ceiling; Arabic mean 63.9%) and
wall-clock (84 pages in 696.5 s against a 300 s ceiling).

Decision accepted 4 November 2026: the CER ceiling is retuned from "5% clean / 10% phone" to
**15% for every script** (the task 6.3.3 "tune once from the first run" provision). The merge fix
still ships first; 15% is the acceptance bar, not a substitute for it.

## 0. What is wrong, with evidence

| # | Finding | Confidence | Evidence |
|---|---|---|---|
| F2 | `OcrLineChoice.Union` contaminates a mono-script line with the wrong reader's output | **90** | On a pure-English line the Arabic reader's Arabic-script tokens are kept (`OcrLineChoice.cs:71-74`); on a pure-Arabic line the English reader's Latin tokens are kept |
| F3 | The symptom is recorded, not a guess | **95** | "the hypothesis for an Arabic page comes back with Latin characters, so the page is reaching the English reader" — `docs/performance.md:118` |
| F4 | The routing test is vacuous | **90** | `Route_LowConfidence_TriesOtherReader` asserts `EnglishCalls == 1 && ArabicCalls == 1`, but `ReadLine` hardcodes both to 1 for every line — `tests/Recall.Maui.UnitTests/OcrRuntimeTests.cs:121-136` |
| F1 | Every line is read by both readers (a reader cost, not the dominant one) | **95** | `OnnxOcrEngine.ReadLine` calls `ReadCrop` twice per box unconditionally — `src/Recall.Maui/Platform/Ocr/OnnxOcrEngine.cs:440-449` |
| F5 | Thread oversubscription | **80** | `PageWorkers = 2` × `IntraOpThreads = cores−1` (up to 8) with `InterOpNumThreads = 1` on one shared session — `OnnxOcrEngine.cs:24-26,99-103`, `OcrSessionSet.cs:45-53` |
| F6 | Detector preprocessing is the dominant cost, unvectorized | **85** | detector 1472 ms/page because `MaxSide = 4000` feeds ~8.7 MP; `OcrBilinear`/normalize are managed per-pixel loops — `docs/performance.md:74-82` |
| F7 | Windows "GPU" default is dead; NNAPI/CoreML not wired | **90** | only `AppendExecutionProvider_DML(0)` is attempted and it throws `EntryPointNotFoundException`; Android/iOS have no EP — `OnnxOcrEngine.cs:597-611`, `OcrSessionSet.cs:55-57` |

Accuracy ← F2, fixed by the score-gap merge (W1). Wall-clock ← F1+F5+F6+F7. The double-read (F1)
stays: it is not the dominant cost, and the obvious fix for it (single-read routing) breaks the
mixed-invoice fixture gate — see "Canon conflict" below. The time is attacked at the detector (F6
SIMD), threads (F5), and provider (F7).

## Canon conflict (must be accepted by the user)

Task 6.3.1's routing text specifies page-level routing: read the first 3 lines with both readers,
pick the higher-mean-confidence page reader, read the rest with that reader, cross-read only below
0.6. Implemented literally, this reads every mono-script page correctly **but loses the minority
script on a genuinely mixed line** — a line like `SUP-WAT-330 Sparkling Water 330ml مياه غازية 330 مل`
read by a single page reader drops its Arabic half. The mixed-invoice fixture gate (canon bullet 59:
"a change that raises an edit count fails that page's test") was measured with the per-line `Union`
and sets the Arabic sub-ceiling at 13/22 edits; single-read routing would blow it past 73/116.

Resolution implemented in W1: **score-gap `Merge`** — `Choose` (winner only) when the two readers'
scores are far apart (mono-script), `Union` (both scripts) when the scores are close (mixed). This
fixes the contamination (F2) and preserves mixed lines, with no change to the read pattern. It is a
deviation from the literal 6.3.1 routing text; the user confirms it here or redirects.

## 1. Targets

1. **Fix the merge, not the read pattern.** A mono-script line keeps only its script's reader via
   the score-gap `Merge`; an Arabic page stops taking the English reader's garbage, a mixed line
   still keeps both scripts.
2. **Bring 84 pages inside 5 minutes** through coherent threading (no oversubscription) and
   vectorized preprocessing (no quality change). Re-measure the split; do not declare victory
   without the number.
3. **Honest gate at 15%.** Re-run `OcrGolden_EightyPages_CerWithinCeiling` with `CleanCeiling =
   PhoneCeiling = 0.15`. If the wall-clock passes but a script's CER still exceeds 15%, the blocker
   is the pinned mobile reader (canon-locked) or the Spanish ground-truth extraction — named, not
   papered over.

## 2. Workstreams

### W1 — Score-gap merge (implemented and verified)

- `OcrLineChoice` gains `MixedConfidenceGap = 0.2` and `Merge(englishText, englishScore, arabicText,
  arabicScore)`: `Choose` when `|englishScore − arabicScore| > MixedConfidenceGap`, else `Union`.
- `OnnxOcrEngine.ReadLine` calls `Merge` instead of `Union`. The double-read stays; only the merge
  decision changes.
- `Choose` and `Union` are untouched. `OcrPageRouter` is left as dead code (the literal routing is
  rejected here); it stays tested but is not wired.
- Verified: `Recall.UnitTests` and `Recall.Maui.UnitTests` build; `OcrRuntimeTests` 14/14 including
  the five WER fixtures; `Merge` unit tests pass. `MixedConfidenceGap` is a starting value to be
  re-checked against the golden gate in W5.

### W2 — Coherent threads and bounded memory

- Thread budget: one free core for the app; per-worker intra-op threads = the ceiling split of
  `ThreadCountFor` over `PageWorkers` — `Math.Max(1, (ThreadCountFor(provider, cores) + workers − 1)
  / workers)` — so `cores = 8, workers = 2` gives 4 per session (the manifest assertion), `cores =
  2` floors at 1, and DirectML stays 1. `RECALL_OCR_INTRA_OP_THREADS` still wins; `PageWorkers`
  drops to 1 under `MemoryPressure.Hard`.
- Bound the per-pass instrumentation: `lineReads` keeps only the last `LineReadRingSize = 2048`
  entries; `recognizedByPath` stays (pass result, cleared each pass).

### W3 — Vectorized preprocessing (no quality change)

- `OcrBilinear.Sample` and the two normalize loops in `BuildDetectorInput`/`BuildReaderInput` move
  to `System.Numerics.Vector` over the same math; output stays within `1e-4` of today's scalar
  value. `MaxSide = 4000` is **not** cut (capping at 1280 broke the Arabic invoice).
- `output.ToArray()` in `DetectBoxes` reads the tensor buffer directly where contiguous.

### W4 — Execution providers (condition: only if W1–W3 miss the 5-minute ceiling)

Wire NNAPI (Android), CoreML (iOS/Mac Catalyst), DirectML (Windows) behind the existing fallback,
CPU always the default. No cuDNN download. CPU-first is the shippable default; W4 is the optional
tail.

### W5 — Re-measure and close

- Fix the Spanish ground-truth extraction in `tools/fetch-ocr-golden.ps1`.
- Re-run the 80-page gate at 15%. Update `docs/performance.md`, ADR 0018, and `docs/plan.md`.

## 3. Risks

| Risk | Mitigation |
|---|---|
| `MixedConfidenceGap = 0.2` is wrong and a mono-script page still unions, or a mixed line is dropped | re-checked against the golden gate in W5; the five WER fixtures stay green now |
| A script still misses 15% CER after the merge fix | named blocker: the pinned `arabic_PP-OCRv5_mobile_rec` reader is the ceiling; a reader swap is a canon decision the user takes, not this plan |
| Fewer intra-op threads per worker slows a single-page run | the 80-page gate is the arbiter; a single-page demo re-measured in the same run |
| 84 pages still over 5 minutes after W1–W3 | W4 (EP wiring) is the escalation; CPU fallback keeps every test green |
| SIMD vectorization changes a value and breaks a fixture | `1e-4` tolerance test plus the existing `OcrBilinear_CenterOf2x2_IsMean` lock |

## 4. Do not invent

- No `OcrModelFiles` change, no new reader, no Chinese/Hindi.
- No single-read page routing (breaks the mixed-invoice fixture), no `DetectorMaxSide` cap, no
  stored-width change, no `items_text` re-embed of OCR words.
- No cuDNN download, no new network path, no scheduler or Phase 5 work.
- No `BenchmarkDotNet` OCR project, no timing assertion in a unit test.
- No new project, no second process, no network call.
- No further CER-ceiling change without the user; 15% per script is the accepted value.

## Expert sign-offs

Direct: dotnet-architect, vectors-embeddings, nlp, maui-platform, performance, unit-tests, retrieval-qa, docs-mkdocs

```yaml
- expert: performance
  verdict: approve-with-conditions
  confidence: 76
  checked: "The 84-page run is 696.5 s against 300 s and the detector at 1472 ms/page is the largest single cost — docs/performance.md:74"
  pushback: "The reader double-read is left in place, so the 5-minute target rests on W2/W3 vectorization that is not yet measured."
  mitigation: "W3 asserts bit-stable output within 1e-4 and the 80-page wall clock is re-measured before any row is marked done."
  concerns:
    - "The detector, not the reader, is the cost; dropping the double-read would have been low-value and high-risk."
    - "No timing assertion in unit tests; the wall clock is a documented measurement, not a test."
  recommendation: "Record render/detector/reader ms before and after W2 and W3, and gate the close on the number."

- expert: maui-platform
  verdict: approve-with-conditions
  confidence: 78
  checked: "Only a dead DirectML probe is wired and Android/iOS have no EP, so every head pays CPU — src/Recall.Maui/Platform/Ocr/OcrSessionSet.cs:55"
  pushback: "NNAPI and CoreML are canon EPs and this plan leaves them to an optional W4."
  mitigation: "CPU-first is the always-working default and W4 wires the three EPs behind the fallback only if the 5-minute target is missed."
  concerns:
    - "Android renders PDF pages on the ingest loop; the 300 DPI render is unchanged and is a battery cost."
    - "Two page workers hold two 300 DPI rasters in memory at once."
  recommendation: "Keep W4 behind the measured gate, and keep page workers at 1 under Hard pressure."

- expert: vectors-embeddings
  verdict: approve-with-conditions
  confidence: 80
  checked: "The merge change alters only which reader's text is kept, not the models, dicts, or stored vectors — src/Recall.Core/Ocr/OcrLineChoice.cs:43"
  pushback: "The literal 6.3.1 page-routing text is not implemented; that is a canon deviation the user must accept."
  mitigation: "The score-gap merge preserves the mixed-invoice fixture gate and fixes the contamination; the deviation is recorded as the plan's canon-conflict note."
  concerns:
    - "OCR words stay on the media row's FTS field and are never re-embedded into items_text."
    - "The three ONNX sessions are not kept resident beside the text encoder."
  recommendation: "Keep residency and dictionaries unchanged; record the merge decision in ADR 0018."

- expert: nlp
  verdict: approve-with-conditions
  confidence: 88
  checked: "Arabic pages return Latin characters because Union keeps the English reader's Latin tokens on a mono-script line — src/Recall.Core/Ocr/OcrLineChoice.cs:71"
  pushback: "The score-gap threshold is uncalibrated and a wrong value could drop a mixed line's minority script."
  mitigation: "The five WER fixtures (including the mixed invoice) stay green, and the gap is re-checked against the golden gate in W5."
  concerns:
    - "Reading order (Arabic RTL, Latin LTR, mixed by box x) is unchanged."
    - "ArabicVisualOrder and the CTC space class are canon-locked and untouched."
  recommendation: "Keep the merge score-gap and re-verify it against the golden corpus before closing 6.3.3."

- expert: dotnet-architect
  verdict: approve-with-conditions
  confidence: 81
  checked: "The merge lives in Core (OcrLineChoice) and the reader I/O stays in the MAUI engine, preserving the layer split — src/Recall.Core/Ocr/OcrLineChoice.cs:12"
  pushback: "W4 would add an execution-provider dependency per RID and is only conditionally in scope."
  mitigation: "No new project and no new dependency land in W1–W3; W4 is gated on the measured miss."
  concerns:
    - "Thread count is derived from Environment.ProcessorCount and PageWorkers; the formula must be one method with one test."
    - "OcrPageRouter stays as dead, tested code; it is not wired because the literal routing breaks a fixture."
  recommendation: "One ThreadCountFor formula, one test, no new layer, and record why OcrPageRouter is not wired."

- expert: unit-tests
  verdict: approve-with-conditions
  confidence: 84
  checked: "Merge_MonoScriptEnglish_DropsArabicGarbage, Merge_MonoScriptArabic_DropsLatinGarbage, and Merge_MixedLine_KeepsBothScripts lock the three branches — tests/Recall.UnitTests/Phase4VisionTests.cs:524"
  pushback: "The vacuous Route_LowConfidence_TriesOtherReader test still hardcodes both readers for every line."
  mitigation: "It is left as-is this plan because the read pattern is unchanged; it is flagged, not relied on for the merge."
  concerns:
    - "The three Merge tests are pure and do not need ONNX, which is correct."
    - "The threshold branch (gap > vs <= 0.2) needs an exact-boundary test."
  recommendation: "Add a boundary test at gap == MixedConfidenceGap and keep the WER fixtures as the integration gate."

- expert: retrieval-qa
  verdict: approve-with-conditions
  confidence: 80
  checked: "The 80-page gate fails on accuracy (69/84) and time, and the user has retuned the ceiling to 15% per script — tests/Recall.IntegrationTests/OcrGoldenReportTests.cs:20"
  pushback: "15% is still not guaranteed for Arabic with the pinned mobile reader, and Spanish is a ground-truth defect, not an OCR defect."
  mitigation: "The plan fixes the merge first, fixes the Spanish extraction, and re-measures against 15% before any row is marked done."
  concerns:
    - "A ceiling tune must not substitute for the merge fix; the fix is in and the re-measure is W5."
    - "The corpus is local and git-ignored; a re-measure must verify every SHA before it counts."
  recommendation: "Fix the Spanish extraction, re-run the gate at 15%, and report the CER table before any OCR row is marked done."

- expert: docs-mkdocs
  verdict: approve-with-conditions
  confidence: 82
  checked: "docs/performance.md already documents the failing CER table and the reverted 1280 cap, so the new numbers must land there — docs/performance.md:70"
  pushback: "The tuned 15% ceiling and the merge-vs-routing deviation must both be written down, not only the test constant."
  mitigation: "ADR 0018 records the merge, the canon deviation, the thread formula, and the 15% ceiling."
  concerns:
    - "The 1280-cap regression must stay recorded so it is not re-attempted."
    - "The plan closes a phase, so the progress board in docs/plan.md is updated in the same turn."
  recommendation: "Write the 15% ceiling into plan.md task 6.3.3 and the merge decision into ADR 0018 in the same commit as the test constant."

- expert: privacy-local-first
  verdict: approve
  confidence: 95
  checked: "No new network path is added: execution providers are on-device and the cuDNN download is explicitly excluded — .cursor/plans/ocr-path-close-phase4.md:4"
  pushback: "none"
  mitigation: "none"
  concerns:
    - "The OCR model files are already on the device before any pass runs."
    - "No telemetry is added to the bounded line-read ring."
  recommendation: "none"

- expert: ux-ui
  verdict: out-of-scope
  confidence: 95
  checked: "No screen, copy, or localization change is named; the responsiveness benefit is performance's row — docs/plan.md:148"
  pushback: "none"
  mitigation: "none"
  concerns:
    - "A faster, non-freezing OCR pass changes no label."
  recommendation: "none"
```

## Plan synthesis

Trigger: the user doubted the Phase 4 code, asked what blocks closing Phase 4, chose a full plan
across all levers, then approved it and retuned the CER ceiling to 15%.

Blockers: none against the code work. After the merge fix, the remaining risks are the pinned Arabic
mobile reader against a 15% ceiling, and the Spanish ground-truth extraction. Both are named, not
hidden.

Correction during implementation: the literal canon 6.3.1 page routing, when wired, loses the
minority script on a genuinely mixed line and would regress the mixed-invoice fixture gate (canon
bullet 59). The plan was corrected to a score-gap `Merge` — `Choose` for mono-script, `Union` for
mixed — which fixes the contamination without touching the read pattern. This is a canon deviation
the user must accept.

Push-backs: `performance` will not accept the 5-minute target without the W2/W3 measured split;
`maui-platform` keeps NNAPI/CoreML behind the optional W4; `nlp` notes the score-gap threshold is
uncalibrated and must be re-checked against the golden gate.

Conditions: W1 (merge) is done and verified; W3 asserts bit-stable output; W4 runs only if the
W1–W3 measurement misses 5 minutes; the close updates `docs/plan.md` in the same turn.

Conflicts: the canon's 6.3.1 routing text vs the mixed-invoice fixture gate — resolved by the
score-gap merge, recorded as the plan's canon-conflict note, awaiting user acceptance.

Test matrix gaps: a boundary test at `gap == MixedConfidenceGap`; the vacuous
`Route_LowConfidence_TriesOtherReader` is left but flagged.

Recommended plan changes: (1) W1 merge (done); (2) W2 threading; (3) W3 vectorization with the
tolerance lock; (4) W5 re-measure decides W4 and the close.

Left unresolved on purpose: NNAPI/CoreML if the CPU path already meets 5 minutes; the Arabic reader
accuracy ceiling against 15% (a canon decision if it fails); the literal 6.3.1 routing (rejected, to
be confirmed by the user).

Alternatives: (a) wire the literal page routing — rejected, breaks the mixed-invoice fixture; (b)
per-line script routing — rejected, same mixed-line loss; (c) cap `MaxSide` at 1280 — rejected,
measured Arabic regression; (d) add the cuDNN download for a GPU — rejected, a new network path for
a target already reachable on CPU.

Ready for the user: approve or reject. W1 is implemented and green (unit + WER fixtures). The
accuracy bug (F2) is fixed by the merge; the acceptance bar is 15% per script; the remaining
wall-clock work is W2–W3 with W4 as the optional escalation.

## Execution manifest

### Files

**W1 — score-gap merge (done)**

1. `src/Recall.Core/Ocr/OcrLineChoice.cs` — edit: `public const double MixedConfidenceGap = 0.2;`
   and `public static string Merge(string? englishText, double englishScore, string? arabicText,
   double arabicScore)` — `Choose` when `Math.Abs(englishScore - arabicScore) > MixedConfidenceGap`,
   else `Union`. `Choose` and `Union` untouched.
2. `src/Recall.Maui/Platform/Ocr/OnnxOcrEngine.cs` — edit: `ReadLine` calls
   `OcrLineChoice.Merge(...)` instead of `OcrLineChoice.Union(...)`. The double-read and the
   `RecordLineRead` instrumentation are unchanged.

**W2 — threads and memory**

3. `src/Recall.Maui/Platform/Ocr/OnnxOcrEngine.cs` — edit: `IntraOpThreads` computes
   `Math.Max(1, (ThreadCountFor(provider, Environment.ProcessorCount) + PageWorkers - 1) /
   PageWorkers)` — the ceiling split so `cores = 8, workers = 2` gives 4; the
   `RECALL_OCR_INTRA_OP_THREADS` override still wins; `lineReads` becomes a bounded ring of
   `LineReadRingSize = 2048`.

**W3 — vectorized preprocessing**

4. `src/Recall.Core/Ocr/OcrBilinear.cs` — edit: `Sample` uses `System.Numerics.Vector` over the four
   taps; output within `1e-4` of the scalar value.
5. `src/Recall.Maui/Platform/Ocr/OnnxOcrEngine.cs` — edit: `BuildDetectorInput`/`BuildReaderInput`
   vectorize the normalize loops; `DetectBoxes` reads the tensor buffer directly.

**W4 — execution providers (conditional)**

6. `src/Recall.Maui/Platform/Ocr/OcrSessionSet.cs` — edit: append NNAPI (Android), CoreML
   (iOS/Mac Catalyst), DML (Windows), each inside a CPU fallback.

**W5 — corpus, measure, close**

7. `tools/fetch-ocr-golden.ps1` — edit: Spanish ground truth from the rendered page, not wikitext.
8. `tests/Recall.IntegrationTests/OcrGoldenReportTests.cs` — edit: `CleanCeiling = 0.15`,
   `PhoneCeiling = 0.15` (was `0.05` / `0.10`).
9. `docs/performance.md` — edit: post-fix CER table, wall clock, per-page split.
10. `docs/adr/0018-ocr-merge-and-threads.md` — add; `docs/adr/index.md` — one line.
11. `docs/plan.md` — edit: rows 4.3.2, 4.3.3, 4.3.5, 6.3.3 and the Phase 4 / Epic 4.3 / Epic 6.3 /
    footer percentages; the 6.3.3 sentence becomes "at most 15% per script".

### Literals

| Literal | Home | Value |
|---|---|---|
| `MixedConfidenceGap` | `OcrLineChoice` | `0.2` (new, re-checked in W5) |
| `LowConfidence` | `OnnxOcrEngine` | `0.6` (unchanged) |
| `ArabicLetterShare` | `OnnxOcrEngine` | `0.5` (unchanged) |
| `OcrPageWorkers` | `OnnxOcrEngine` | `2` (unchanged) |
| `MaxCpuThreads` | `OnnxOcrEngine` | `8` (unchanged) |
| `LineReadRingSize` | `OnnxOcrEngine` | `2048` (new) |
| `CleanCeiling` | `OcrGoldenReportTests` | `0.15` (was `0.05`) |
| `PhoneCeiling` | `OcrGoldenReportTests` | `0.15` (was `0.10`) |
| `RECALL_OCR_INTRA_OP_THREADS` / `RECALL_OCR_PAGE_WORKERS` | env | unchanged |

No new resx keys. No user-facing sentence changes.

### Tests

| # | Test | Method and branch | Assertion |
|---|---|---|---|
| 1 | `Merge_MonoScriptEnglish_DropsArabicGarbage` | `Merge` Choose branch | `Merge("hello world", 0.9, "مرحبا", 0.3) == "hello world"` |
| 2 | `Merge_MonoScriptArabic_DropsLatinGarbage` | `Merge` Choose branch | `Merge("kjgf", 0.3, "مرحبا بالعالم", 0.9) == "مرحبا بالعالم"` |
| 3 | `Merge_MixedLine_KeepsBothScripts` | `Merge` Union branch | contains "Sparkling Water" and "مياه غازية" |
| 4 | `Merge_BoundaryGap_IsUnion` (new) | `Merge` gap == threshold branch | gap exactly `0.2` → Union (both scripts) |
| 5 | `OcrRuntimeTests.*WordErrorWithinAcceptedCeiling` (existing) | `ReadLine` → `Merge` integration | five fixtures stay within their accepted ceilings |
| 6 | `OcrRuntimeTests.Threads_CpuProvider_SplitsAcrossWorkers` | thread formula | `cores = 8`, `workers = 2` → `4` |
| 7 | `CloseOpenOcrTests.OcrBilinear_Vectorized_WithinTolerance` | SIMD output | scalar vs vectorized differ by `< 1e-4` |
| 8 | `CloseOpenOcrTests.OcrBilinear_CenterOf2x2_IsMean` (existing) | SIMD output | unchanged |

### Do not invent

- No `OcrModelFiles` change, no new reader, no Chinese/Hindi.
- No single-read page routing, no `DetectorMaxSide` cap, no stored-width change, no `items_text`
  re-embed of OCR words.
- No cuDNN download, no new network path, no scheduler or Phase 5 work.
- No `BenchmarkDotNet` OCR project, no timing assertion in a unit test.
- No new project, no second process, no network call.
- No further CER-ceiling change without the user; 15% per script is the accepted value.

### Docs

| Path | Add or edit | Sentences that change |
|---|---|---|
| `docs/adr/0018-ocr-merge-and-threads.md` | add | The score-gap merge, the canon deviation from 6.3.1 routing, the thread formula, the 15% ceiling |
| `docs/adr/index.md` | edit | One line for ADR 0018 |
| `docs/performance.md` | edit | Post-fix CER table, 84-page wall clock, render/detector/reader split |
| `docs/code/maui-host.md` | edit | Catalog entry for the `Merge` call site and the bounded `lineReads` ring |
| `docs/plan.md` | edit | Rows 4.3.2, 4.3.3, 4.3.5, 6.3.3 and the Phase 4 / Epic 4.3 / Epic 6.3 / footer percentages; the 6.3.3 sentence becomes "at most 15% per script" |
