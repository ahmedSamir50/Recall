# Recall working canon

Working canon for the expert panel and implementation work (reset 10 Dec 2026 per ADR 0020). `InitDocs/` is the historical initial idea (plan + technical details marked v1.2, plus the IdeaTank brief). It is **not** the final specification.

When a passage in `InitDocs/` or an older ADR conflicts with this file or ADR 0020, ADR 0020 and this file win.

## Product

Recall is an on-device multimodal second brain. One .NET 10 MAUI Blazor Hybrid codebase compiles for `android-arm64`, `ios-arm64`, `win-x64`, and `maccatalyst-arm64`. `linux-x64` is a v1 RID with no MAUI GUI shell. v1.0 runtime-verified ship targets are **Windows (`win-x64`)** and **real Android ARM (`android-arm64`)**; `ios-arm64` and `maccatalyst-arm64` stay compile-verified on CI (`apple-compile.yml`) and are not claimed as runtime-verified until tested on physical Apple hardware. v1 is local-only: no server, no accounts, no cloud embedder, no cloud vector database, no web client, no remote crash telemetry.

The moat is three constraints at once:

1. **Privacy** — user content and vectors do not leave the device, verified statically (`BannedSymbols.txt`) and at runtime (OS-level zero-egress capture after model download).
2. **Latency** — embedder and vector database stay in the same process.
3. **Density** — Matryoshka truncation + 2,048-token default context budget keep a large personal multimodal corpus inside real phone and 8 GB laptop memory limits.

## Stack (locked for v1 unless the user changes it)

| Piece | Choice |
|---|---|
| TFM | `net10.0` (.NET 10 LTS). Not .NET 9. .NET 11 RC1 is not the target until text embedder and ZVec search are measured faster on `net11.0`. |
| UI host | MAUI Blazor Hybrid. Razor UI shared. Tailwind owns layout and screen chrome. MudBlazor is not a v1 dependency. One `ShellUiStore` snapshot in `Recall.UI` is the only UI state source for theme, locale, route, and grants. No Blazor WebAssembly. No second Native AOT desktop codebase in v1. No web client. |
| RIDs | `android-arm64`, `ios-arm64`, `win-x64`, `maccatalyst-arm64`, `linux-x64`. `linux-arm64` and `win-arm64` are not v1 RIDs. `Recall.Maui` does not target `linux-x64`. `android-x64` is an emulator-only diagnostic build and never counts as a mobile proof gate. |
| Vector DB | In-house NuGet id `ZVec.NET` at `1.0.0-beta.6` (owned source tree `D:\A_S\AdamSystems.ZVec.NET`, reports `1.0.0-beta.6+zvec.0.7.0`; do not restore a package named `AdamSystems.ZVec.NET`). Rebuilding `libzvec_c_api.so` at 16 KB page alignment (`7.2.4`) gates Android v1.0 release. Publishing a consumable feed/NuGet package precedes external contributor build claims (`P.3.2`). |
| Embedder | EmbeddingGemma 2 through in-process `llama.cpp` vendored at tag `b11455` (commit `abeada3`) via `native/recall_embed.c`. No `LLamaSharp 0.30.0`, no helper process, no listen port, no fine-tune, no cloud embedding API. Text uses `LlamaTextEmbeddingEncoder` on `embeddinggemma-2-Q8_0.gguf` (mobile quant alternatives `Q5_K_M`/`Q4_K_M` are scientifically evaluated in `A.2.9` before locking mobile weights). Vision and audio use `mmproj-embeddinggemma-2-Q8_0.gguf` through `mtmd_init_from_file` **evaluated through the Gemma 4 transformer (`mtmd_helper_eval_chunks` + mean pooling + 512→768 projection)** — raw pre-transformer zero-padded tokens are forbidden (spike `4.0.1`). |
| OCR | Lightweight, fast, retrieval-first ONNX Runtime (`Microsoft.ML.OnnxRuntime`) with hardware EP acceleration (DirectML / NNAPI / CoreML) where verified + CPU fallback. Models and hashes are unified in configuration. |
| Checkpoints & Op-log | SQLite `checkpoints.db` (ingestion cursors, job state, crash-recovery cursor, and **transactional SQLite op-log outbox** in the same commit). |
| Tests | xUnit, FluentAssertions, FsCheck for MRL invariants, BenchmarkDotNet on diverse real-scale vectors, `tools/mrl-eval` & `Recall.CorpusTests` for offline MRL and 7-language retrieval gates. |

EmbeddingGemma 2 facts the panel must not invent past:

- Native width **768** in **one unified cross-modal vector space** shared across text, code, images, video frames, and audio (gated by hard verification spike `4.0.1`).
- Stored widths in play: **768 / 512 / 256**. **128 is blocked for every stored vector.** Text is stored at **512** until offline `tools/mrl-eval` clears **256**. Image, video, and audio start at **768** and move to **512** (or **256** once cleared offline) when they pass the age cutoff for a pinned model SHA-256 that passed offline MRL validation.
- Because all modalities share the unified 768-d space (once `4.0.1` passes), a **text query** embeds once to 768-d, uses the L2-renormalized 512-d prefix for `items_text` and old media collections, and uses the full 768-d vector for recent `items_image`, `items_video`, and `items_audio` collections — alongside BM25 full-text matching on notes, OCR words, and sibling transcripts.
- Text-only **270M**, text+vision **440M**, full multimodal **740M** (adds audio tower).
- Model context supports up to **8,192** tokens, **but default/mobile runtime context is capped at `n_ctx = n_batch = n_ubatch = 2048`** (matching `DocumentPatchPlanner` target) to eliminate ~1.4 GiB compute scratch overhead; ≥16 GB desktop devices may optionally tier higher only after measured verification.
- L2-normalize the full 768 vector before cosine. After any Matryoshka cut, L2-normalize the slice again. A second model run is only for growing a vector whose tail was discarded (pin regrow).
- Text prefixes follow the model card and apply to text only. Search: `task: search result | query: {query}`. Cluster: `task: clustering | query: {content}`. Classify: `task: classification | query: {content}`. A titled document is `title: {title} | text: {content}`. Pictures, video frames, and audio get no prefix.

## v1 behavior

- **Scope-only capture.** The user grants paths and per-path file types. Search hits only those paths and types. A parent path overrides any child path in one tree check. A `content://` child is inside the grant whose reader enumerated it (verified via stored `grant_path`, never broken by path-prefix post-filters). Filesystem watchers (or the iOS foreground scan) are the ingest trigger. Missed files are ingested when the window opens; the search page does not offer Index now. A header retry runs another pass when paths are still Reading or Missing. Unfinished rows also retry on a fifteen-second clock that reads cursor rows only (default wait 5 minutes, range 1–60 in Preferences). A GPU reading above 80 °C pauses the current file without unloading the text encoder; no reading means no thermal pause. No clipboard, camera-roll, screen, or microphone capture in v1. An idle signal runs the next ingest; a busy signal defers it without dropping the file.
- **iOS** cannot background-watch the filesystem. v1 scans scoped paths on foreground resume and diffs against `checkpoints.db`.
- **Memory & mandatory user RAM warnings.** Platform RAM probes read real OS available memory (`ActivityManager.MemoryInfo` on Android, `os_proc_available_memory()` on iOS, OS memory on desktop — never `GC.GetGCMemoryInfo()` app-heap cap on mobile). **Minimum RAM** and **Recommended RAM** requirements per device class must be measured on real hardware (`U1`, `U2`), documented in README and docs, flagged at runtime, and **clearly warned to users in both Arabic and English** (including what degrades or pauses below recommended/minimum).
- **Modalities.** Text, code, text-layer PDFs, images, sampled video frames (1 JPEG every 2 s), and audio. **Mobile audio (740M) stays desktop-only in v1** until real `android-arm64` RSS passes for text + vision + audio. The media `mmproj` (`mmproj-embeddinggemma-2-Q8_0.gguf`, SHA-256 `c4a8a52691ecef40618438928bdf9e68379b854e24166f292592353db0aab64f`) downloads only when image, video, or audio is enabled, opens for one ingest pass, and closes in `finally`. Do not keep text, vision, audio, and OCR sessions loaded together outside controlled single-pass budgets. No microphone recorder.
- **No ASR, ever.** Do not add a speech-to-text model. Attach sibling transcript files (`.srt`, `.vtt`, `.sbv`, `.ass`, `.ssa`, `.ttml`, including language tags like `talk.en.vtt` and `talk.ar.vtt` in UTF-8 byte order) to their matching audio/video item; never index them as standalone documents and never extract hidden embedded captions.
- **Models are downloaded, not bundled.** Weights never ship inside installers. Download enabled model files into app data and verify SHA-256. Model download is the **only** allowed network call in v1; `HttpClient` lives strictly in the MAUI download adapter, never in `Recall.Core`.
- **Collections & ZVec hygiene.** Text is one collection (`items_text`) at 512d. Image, video, and audio each have a long collection (768d) and an `_old` collection (512d, or 256d once cleared offline). One width per collection; never keep both age copies of the same item. `ZVecFactory` uses process-scoped singleton shutdown (never `factory.Shutdown()` inside a single collection's `Dispose()`). Any `collection.Update` during reconcile or OCR word updates must fetch `includeVector: true`, check `.IsSuccess`, open existing collections first, and resolve each `content_id`'s true grant path and encoder hash from `checkpoints.db`. `TrySetWords` must update whichever collection (long or `_old`) holds the item.
- **Offline MRL age-shortening & pins.** MRL 768d→512d (and 768d→256d) quality gates run **offline per pinned model SHA-256** in `tools/mrl-eval` / `Recall.CorpusTests` (`N ≥ 200+` real items, distinct queries ≠ stored items). Hardcoded developer paths (`D:\A_S\Recall_DemoData`) are forbidden in `Recall.Core`. Production enables age-shortening for model hashes validated offline. User picks cutoff **2, 5, or 7 years** (default 2, UTC last-write time; missing time does not move; younger time does not regrow; only Pin regrows). Delete long row after short insert and atomic alias move.
- **Hybrid cross-modal query.** Dense HNSW + BM25 FTS (`DefaultOperator = ZVecFtsDefaultOperator.Or` on both text and media FTS so natural-language multi-word queries work) + scalar filter (`path_live`, `encoder_hash`, `grant_path`) inside the query before the 64-item raw cap. Pending reconciles run before text, picture, and audio searches. One unweighted RRF (`k = 60`) fuses dense + BM25 (and long + old collections), followed by per-file collapse (max RRF; tie keeps earlier ordinal/start). Home groups results into Text, Images, Videos, and Audio with at most 20 cards per group (`GroupCap`). Bypassing RRF is a review block. Once spike `4.0.1` restores true cross-modal vectors, text queries dense-search all enabled modalities in the unified space, and the `PictureExactFile.Promote` SHA-256 hack is retired.
- **Code files, skip folders, secrets, databases, lock files, `.gitignore`, and skip screen.** Unchanged from v1 lock: Code flag = 16 (included in All), embedded into `items_text` at 512d with `title: {file name} | text: {content}` (no separate code collection, no `code:` prefix); built-in skip folders (`node_modules`, `.git`, `bin`, `obj`, `vendor`, `.ssh`, `.aws`, etc.), secrets (`.env*` except `.env.example`, `.pem`, `.key`, `id_rsa*`, `credentials.json`, etc.), database extensions (`.db`, `.sqlite*`, etc.; `.sql` stays readable), lock files, and `.gitignore` / `.git/info/exclude` inside the grant are never read. Preferences screen `Skipped files` / `الملفات المتخطاة` shows non-removable built-ins plus user-added/removable entries.
- **Encoder-file repair.** Each collection and `checkpoints.db` track `encoder_hash` (not part of content id). Hash mismatch sets `Reading`, deletes old row, re-embeds under the same content id, then sets `Finished`; filter hides stale hashes.
- **Numeric spans, cloud files, dataset folders.** Non-code spans need ≥1 letter and `letters * 4 >= otherNonSpaceChars` to be dense-embedded (otherwise `bm25_only` in `checkpoints.db`; code files stay dense). Cloud-only/dehydrated files are never downloaded or indexed. Non-root folders with ≥300 direct media files and ≥70% machine-made names (32-hex, UUID, or ≥12 digits) are skipped and reported once (`Skipped a generated folder.` / `تم تخطي مجلد مُولَّد.`).
- **Lightweight, fast, retrieval-first OCR (ADR 0020).** The old `canon.md` reader/resize freeze and 5% academic CER bar are **lifted**. OCR exists to make scanned Arabic & English PDFs and printed text in images **searchable by keywords quickly and lightly**, not to achieve publishing-grade transcription. Keep models lightweight and fast, drop 8.7 MP `MaxSide = 4000`, fix wasteful double-reads and the 63.9% Arabic CER defect, wire GPU/EP acceleration (DirectML/NNAPI/CoreML) with CPU fallback, unify OCR model pins/hashes in config, and **explicitly unload OCR sessions before media/audio encoders load** (no resident overlap). Gate `6.3.3` on scanned Arabic & English keyword-search recall + fast pages/sec throughput + sane CER sanity ceiling.
- **Place & audio windows.** PDF segments store page + char spans; audio/video segments store `start_seconds` and `end_seconds` (opening seeks to start). Audio windows are 11,200 ms with 5,600 ms hop; short tails extend the last window. Video frames are 1 JPEG every 2 s.
- **Long documents.** Notes and PDFs share `DocumentPatchPlanner`: target 2,048 tokens (matching default `n_ctx = n_ubatch = 2048`), lookback 512, overlap 256–384 starting at a sentence, paragraph→sentence→whitespace snap, `MaxPatchesPerDocument = 512`, `PdfPig 0.1.16` + `PdfTextOrder` for Arabic presentation forms, encoder hash suffix `:patch-v3`. Broken Arabic PDF pages (Arabic letter + 3+ U+FFFD) queue into `ocr_page`.
- **Keyword folding.** NFKC; strip U+0640, U+064B–U+065F, U+0670; normalize U+0622/U+0623/U+0625/U+0671 → U+0627; each Han character is one token; non-Han runs use `Standard` + `Lowercase`. Do not normalize Yeh/Alef Maqsura/Teh Marbuta or add Hindi/French stemmers. Cards show raw text.
- **Indexes.** Plain HNSW (`M=16`, `efConstruction=200`, query `EfSearch=64`, `QuantizeType=Undefined`) on every v1 RID. Never create `ZVecHnswRabitqIndexParam` or DiskANN in v1. Enable quantization only if a real diverse benchmark proves ~2–3× faster query time without unacceptable recall loss.
- **Zero LLM in v1.** No chat UI, no generative summary, and no helper process. Cluster labels stay deterministic. v1.5 opt-in local notes (`Qwen3-0.6B`) use the **existing in-process `llama.cpp` GGUF runtime** (not ONNX Runtime GenAI), stay off by default, and unload before encoders load.
- **Sync is design-only in v1.** Schema stays sync-ready: content-addressable IDs, **transactional SQLite op-log outbox** inside `checkpoints.db`, `ISyncAdapter` stub, feature flag off. Unused `ISecureStorage` is removed from v1 until v1.5 sync/encryption needs it.
- **Device identity from day 0.** Public platform device id (rejecting known-bad Android id `9774d56d682e549c`, random fallback only when empty/bad/not-ready) + immutable native OS name + editable display name. Never sent on the network.
- **User-facing copy:** Arabic and English (`ar`, `en`) only, RTL for Arabic.
- **Retrieval golden set (v1.0 canonical per ADR 0008):** **Arabic, English, French, German, Spanish, Dutch, and Portuguese** evaluated on a real distractor corpus (`N ≥ 200–500`, paraphrased/cross-lingual queries, Recall@10 spread ≤5 points). Chinese and Hindi retrieval stay v1.5.

## Solution shape

```
Recall.slnx
  src/Recall.Core/          # no MAUI, no UI, no HttpClient/Sockets, no hardcoded dev paths
  src/Recall.UI/            # Razor class library, depends on Core abstractions
  src/Recall.Maui/          # composition root and platform heads
  src/Recall.Adapters/      # llama.cpp P/Invoke and ZVec.NET adapters
  src/Recall.Benchmarks/    # BenchmarkDotNet diverse-vector + real llama.cpp suite
  tests/Recall.UnitTests/
  tests/Recall.Maui.UnitTests/
  tests/Recall.IntegrationTests/
  tests/Recall.BenchTests/
  tests/Recall.CorpusTests/ # real offline MRL + 7-language golden retrieval gates
  tools/corpus-builder/
  tools/mrl-eval/
  docs/                     # Latest App Docs (MkDocs). docs/plan.md is the only progress table.
  InitDocs/                 # historical seed, kept
```

## Non-negotiables (block if proposed)

- Sending vectors, file contents, device ids, or user data off the device (enforced statically AND via runtime zero-egress capture).
- A cloud embedding API, hosted vector database, remote telemetry, or remote crash reporter in v1 (`U3` closed local-only).
- A cloud language model, chat UI, generative summary, or helper process in v1.
- A speech-to-text model (sibling transcript files only).
- Ambient OS capture in v1 (no clipboard, camera-roll, screen, or mic capture).
- Bundling model weights in installers.
- Storing any vector at 128 dimensions or below.
- Zero-padding pre-transformer projector vectors as fake 768-d embeddings.
- Creating HNSW-RaBitQ or DiskANN in v1.
- Keeping text, vision, audio, and OCR models resident simultaneously outside measured memory budgets.
- Hardcoding developer machine paths (e.g. `D:\A_S\Recall_DemoData`) in production assemblies or passing vacuous tests (identical-vector benchmarks, 4-item or 7-item Recall@10 gates).
- Blazor WebAssembly or a second desktop codebase beside MAUI in v1.
- Shipping user-facing copy in only one language (`ar` and `en` required).
- Calling an interface covered when any method or branch lacks a real failing test (`test-honesty.md`).

## Open measurements (tracked in `docs/decisions/open.md`)

| ID | Status |
|---|---|
| `4.0.1` | Open — hard cross-modal verification spike in `native/recall_embed.c`. |
| `U1` | Open — ship disk budget on real `win-x64` and `android-arm64` after 2048 context + offline MRL. |
| `U2` | Open — ship RSS budget and measured Minimum / Recommended RAM table per device class. |
| `U9` | Open — mobile quantization Recall@10 (`Q8_0` vs `Q5_K_M` / `Q4_K_M`) and mobile audio RSS feasibility. |
| `U3` | **Closed 10 Dec 2026 (ADR 0020):** Strictly local-only crash logs in v1; no remote crash reporter. |
| `U4–U6, U10–U13` | Closed previously; refined by ADR 0020 (2048 context, retrieval-first OCR, offline MRL, ADR 0008 languages). |
