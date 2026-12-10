Status: audit-reset plan, 10 Dec 2026 (ADR 0020). InitDocs/ is history and is not this plan.

The code map is [index.md](index.md). This file remains the only progress table.

# Recall plan

Build order is phases. Each phase is a set of epics. Each epic is a set of tasks. A task is done when its check is true. A phase is done when its epics are done.

**Status signals.** Every phase, epic, and task carries one of these words. Nothing else counts as a status.

| Signal | Means |
|---|---|
| `done` | The "Done when" check is true and scientifically valid. |
| `partial` | Some of that check is in the tree. The sentence after the check says what is left or why it was re-opened. |
| `not-started` | No code meets that check. |

A parent is `done` only when every child is `done`. A parent is `not-started` only when every child is `not-started`. Any mix is `partial`.

**Progress table.** The table at the end of the v1 board lists status and percent (`done = 100`, `partial = 50`, `not-started = 0`). Every epic, phase, and the `All epics` row is the rounded arithmetic mean of its leaf v1 tasks across Phases 1–8. Do not hide open critical blockers behind a single headline percent.

**Audit Re-Open Ledger (10 Dec 2026 — [ADR 0020](adr/0020-audit-reset-and-scientific-gates.md); prioritized execution order in [asap-remediation.md](asap-remediation.md)).** An independent red-team audit consolidated the prior append-only addenda into their owning phases (preserving all existing Task IDs) and re-opened or added the following items:
- **Added `4.0.1` (`not-started`):** Hard scientific spike proving true unified 768-d EmbeddingGemma 2 cross-modal alignment via `mtmd_helper_eval_chunks` + Gemma 4 transformer + 512→768 projection (replacing raw pre-transformer zero-padded tokens in `native/recall_embed.c`).
- **Re-opened `4.1.1–4.1.3`, `4.2.1`, `5.1.1`, `5.1.3`, `5.1.4`, `6.2.1`, `R.3`:** Restore real 768-d vision/audio embeddings and text→image/video/audio cross-modal search; keep mobile audio desktop-only until mobile RSS passes; retire `PictureExactFile.Promote` hack (`R.3`) once real cross-modal alignment passes; fix `TrySetWordsCore` on `_old` collections and `AudioSearchService` `content://` filter.
- **Re-opened `2.2.1`, `2.2.5`, `A.2.9`, `7.2.1`:** Cap default/mobile `n_ctx = n_batch = n_ubatch = 2048`; replace `GC.GetGCMemoryInfo()` on mobile with real OS memory probes; scientifically evaluate mobile quants; measure real `win-x64` and real `android-arm64` hardware (retiring 1,000-identical-vector, stale ONNX, and `android-x64` emulator proofs); flag, document, and warn users in Arabic & English about Minimum & Recommended RAM.
- **Re-opened `2.3.1`, `3.3.1`, `A.2.11`, `A.2.12`:** Switch ZVec FTS `DefaultOperator` from `And` → `Or` on text & media; fix `Reconcile` (`includeVector: true`, `.IsSuccess` check, open existing media collections, per-`content_id` true grant path and encoder hash, reconcile before picture/audio search); move `ZVecFactory.Shutdown()` to singleton lifetime; make op-log a transactional SQLite outbox in `checkpoints.db`.
- **Re-opened `6.3.1` & redesigned `6.3.3` (`4.3.2`, `4.3.3`, `4.3.5` stay `partial`):** Lift canon OCR freeze; switch to lightweight, fast, retrieval-first ONNX OCR (drop 8.7 MP `MaxSide = 4000` and unconditional double-reads, fix 63.9% Arabic CER defect, wire GPU/EP + CPU fallback, unify OCR pins in config, unload OCR before media/audio loads).
- **Redesigned `6.1.2`, `6.1.3`, `7.1.2`, `7.1.3`, `7.2.4`:** Delete hardcoded `D:\A_S\Recall_DemoData` from `Recall.Core`; move MRL 512d/256d gate offline (`tools/mrl-eval`, `N ≥ 200+`); restore automated OS-level runtime zero-egress audit (`7.1.2`); replace 7-doc verbatim Recall@10 with real `N ≥ 200–500` paraphrased/cross-lingual retrieval across AR, EN, FR, DE, ES, NL, PT (`7.1.3`); gate Android v1.0 release on 16 KB `ZVec.NET` alignment (`7.2.4`).
- **Hygiene (`1.1.2`, `Epic 5.3`, `P.1.1`, `P.3.2`, `v1.5 4.1.1`):** Remove unused `ISecureStorage` from v1 (`1.1.2`); fix `Epic 5.3` status (`partial | 100` → `done | 100`); sync README and external `ZVec.NET` feed readiness (`P.1.1`, `P.3.2`); unify v1.5 `Qwen3-0.6B` on existing in-process `llama.cpp` GGUF (`v1.5 4.1.1`); close `U3` strictly local-only.

**Will not be built in v1:** a web app, clipboard, camera, screen, or microphone capture, a chat UI, a generative summary, a helper process for the embedder, any speech-to-text model, browser history, sync transport, remote crash telemetry (`U3` closed local-only), HNSW-RaBitQ, DiskANN, bundled model weights, stored vectors at 128 numbers, or zero-padded pre-transformer projector vectors.

**Stack for every task:** `net10.0`, MAUI Blazor Hybrid, Tailwind, four buildable shells (`android-arm64`, `ios-arm64`, `win-x64`, `maccatalyst-arm64`) and v1 RID `linux-x64` with no shell (`android-x64` is emulator-diagnostic only and never a ship gate). In-process `llama.cpp` vendored at tag `b11455` (commit `abeada3`) via `native/recall_embed.c` (`LlamaTextEmbeddingEncoder` + fixed multimodal `mtmd` transformer path). In-house NuGet `ZVec.NET` `1.0.0-beta.6` (`Directory.Packages.props`; source tree `D:\A_S\AdamSystems.ZVec.NET`; do not restore `AdamSystems.ZVec.NET`). Git remote: `https://github.com/ahmedSamir50/Recall`, branch `main`. Runtime-verified v1.0 proof hosts: Windows (`win-x64`), real Android ARM (`android-arm64`), and Linux unit tests in WSL/Docker. Apple heads (`ios-arm64`, `maccatalyst-arm64`) compile on GitHub Actions (`.github/workflows/apple-compile.yml`) and are not claimed runtime-verified until tested on physical Apple hardware.

**Content id (Phase 2+):** SHA-256 of modality, source-content hash, stored width, and chunk ordinal (`0` when one vector). Repeated inserts of the same id are skipped, including after restart. First insert appends a local unsent `INSERT` in the transactional SQLite op-log outbox (`3.3.1`). Sync stays off.

**Open measurements (not invented):** `U1` (disk budget), `U2` (RSS budget & Minimum/Recommended RAM per device class), `U9` (mobile quant Recall@10 and mobile audio RSS feasibility). Tracked in [decisions/open.md](decisions/open.md).

---

## Phase 1 — Shell — `partial`

The app opens, speaks Arabic and English, and remembers this device.

### Epic 1.1 — Solution — `partial`

- **1.1.1** — `done` — Create `Recall.Core`, `Recall.UI`, `Recall.Maui`, `Recall.Adapters`, benchmark, and test projects. Core has no MAUI, Razor, or HTTP. UI calls Core ports only. Maui is the only composition root. Done when a phone and Windows build open an empty shell.
- **1.1.2** — `partial` — Add the v1 platform ports: scope watcher, scope manager, video frame sampler, idle detector, model download, index policy. Done when each active v1 port has a fake, no clipboard/camera/screen/mic type exists, and unused `ISecureStorage` is removed from v1 until v1.5 sync/encryption needs it. **Re-opened (ADR 0020):** remove dead empty `ISecureStorage` port from v1.
- **1.1.3** — `done` — Ban `HttpClient`, `Socket`, `TcpListener`, and `UdpClient` inside Core and UI, including the sync stub. Done when a socket in Core fails the build (`BannedSymbols.txt` + `BannedSymbols_ListsHttpClientSocketTcpListenerUdpClient`).

### Epic 1.2 — Screens that can ship — `done`

- **1.2.1** — `done` — Put every visible string in `ar` and `en` resource files; Arabic layout is right to left. Done when `StringsResx_ArabicAndEnglish_HaveTheSameKeys` passes.
- **1.2.2** — `done` — First screen is folder grant: add/remove folders, pick file types, overlap warning, iPhone foreground-scan copy. Done when empty-grant screen works on Windows and Android with Continue disabled.
- **1.2.3** — `done` — Search, results, pin ("keep this easy to find"), age (2/5/7 years, default 2), this-device, and model-download empty states in both languages with `ResourceStrip` in the shell header. Done when routes, empty states, and `AppShell_ShowsResourceStrip` pass.

### Epic 1.3 — This device — `done`

- **1.3.1** — `done` — On first launch store public platform device id (rejecting known-bad Android id `9774d56d682e549c`, random fallback only when empty/bad/not-ready) and immutable native OS device name. Done when `EnsureLoaded_KeepsFirstStoredId_WhenLaterCandidateDiffers` and `ChooseId_RejectsKnownBadAndroidId` pass.
- **1.3.2** — `done` — Editable display name keeping original OS name and device id immutable and never sent on the network. Done when `TrySetDisplayName_LeavesDeviceIdAndOriginalOsNameUnchanged` passes and `BuildRequestUri` takes only public file name and base URI.

---

## Phase 2 — Text search & memory foundation — `partial`

Granted text and code files are indexed and searchable inside real phone and 8 GB laptop memory budgets.

### Epic 2.1 — Model download — `done`

- **2.1.1** — `done` — Download `embeddinggemma-2-Q8_0.gguf` into app data with resume (206/200, `.partial`) and SHA-256 check. Request carries no document name, text, vector, device id, or device names. Done when `DownloadRequestBuilder_OmitsForbiddenPayload` and `DownloadTransfer_PlacesBody` pass.
- **2.1.2** — `done` — Show progress, verifying, hash failure, and retry states in Arabic and English; copy states fetch is model weights only. Done when UI states and `MarkVerifying_SetsPhaseAndClearsFault` pass.
- **2.1.3** — `done` — Keep `.onnx` and `.gguf` weights out of installers (`MauiProject_ContainsNoOnnxWeights`). Done when no weight ships inside the package.

### Epic 2.2 — Text embed, memory budget, and index — `partial`

- **2.2.1** — `partial` — Run EmbeddingGemma 2 through in-process `llama.cpp` (`b11455` / `abeada3`). Mean-pool and L2-normalize 768d; store text at 512d after L2-renormalizing the cut (`128` throws). Cap default/mobile runtime context at `n_ctx = n_batch = n_ubatch = 2048` (slashing ~1.41 GiB compute scratch; optional higher desktop tier ≥16 GB only if measured). Replace `GC.GetGCMemoryInfo()` on mobile with real OS memory probes (`ActivityManager.MemoryInfo` on Android, `os_proc_available_memory()` on iOS). Flag, document, and clearly warn users in Arabic and English about **Minimum RAM** and **Recommended RAM** per device class (including what degrades below recommended). Done when width/cut locks pass, `n_ubatch = 2048` cuts scratch on real hardware, real mobile RAM probes replace GC heap caps, and bilingual Minimum/Recommended RAM warnings are wired and tested. **Re-opened (ADR 0020):** `n_ubatch = 7680` and GC-heap mobile probes currently brick phones and drop 8 GB laptops to `Tight` (media skipped).
- **2.2.2** — `done` — Core `EmbeddingTaskPrefixes` wraps `task: search result | query: {query}` once and `title: {title} | text: {content}` once (double-wrap throws; no InitDocs `[semantic]`/`[search]` prefixes).
- **2.2.3** — `done` — Create one text collection `items_text`: plain HNSW (`M=16`, `efConstruction=200`, `QuantizeType=Undefined`), query `EfSearch=64`, RRF `k=60`, no quantized second index.
- **2.2.4** — `done` — Token counts come from `recall_embed_count_tokens` / uncapped `recall_embed_token_ends` on the loaded GGUF. Split long documents via `DocumentPatchPlanner` (target 2,048 tokens) without averaging chunks or splitting surrogate pairs; no `Tokenizers.DotNet`.
- **2.2.5** — `partial` — BenchmarkDotNet desktop exit (`win-x64`): real **diverse** unit vectors at 10k and 100k scale (not 1,000 identical `[1,0,0,...]` vectors), real **in-process `llama.cpp`** `LoadTextEncoder` (≤ 1,000 ms), `EmbedOneSearchQueryAsync` (≤ 50 ms p95), `InsertOne` (≤ 5 ms mean), and `HybridTop20` (≤ 25 ms p95 at 10k / ≤ 50 ms p95 at 100k) with BM25 `OR` and RRF `k=60`. Exits without a number if model dir is missing. Done when real diverse-vector `llama.cpp` desktop numbers pass and are recorded in [performance.md](performance.md). **Re-opened (ADR 0020):** prior desktop run used 1,000 identical vectors and an invalidated ONNX load timing.
- **2.2.6** — `done` — Code files (flag 16, `Code` / `كود`) embedded into `items_text` at 512d; skip folders, secrets, databases, lock files, `.gitignore`, and Preferences `Skipped files` / `الملفات المتخطاة` screen enforced and tested.

### Epic 2.3 — Query text & hybrid integrity — `partial`

- **2.3.1** — `partial` — Embed the query once; fuse dense HNSW + BM25 FTS (`DefaultOperator = ZVecFtsDefaultOperator.Or` on both text and media FTS so natural-language multi-word queries match partially) + in-query scalar grant/live/hash filters with `ZVecRrfReranker` (`k=60`). Move `ZVecFactory.Shutdown()` to process-scoped singleton lifetime so disposing one collection never breaks sibling collections. Done when skipping RRF throws, out-of-grant paths drop, multi-word partial BM25 queries return hits under `Or`, and multi-collection disposal does not shut down the shared factory. **Re-opened (ADR 0020):** `ZVecTextVectorIndex` and `ZVecMediaVectorIndex` currently hardcode `DefaultOperator.And` and call global `factory.Shutdown()` in `Dispose()`.
- **2.3.2** — `done` — Home search is Find only (no demo cards/fake counts), shows top 20 per modality group (`GroupCap`), opens present files via `ILocalFileOpener`, and marks missing files unavailable.

---

## Phase 3 — Folders, resilience, and indexing closures — `partial`

New, changed, and deleted files inside grants stay current, crash-safe, and accurately reconciled.

### Epic 3.1 — Grants — `done`

- **3.1.1** — `done` — Parent grant overrides overlapping child grant with warning in Arabic and English (`ScopeGrantService` overlap tests pass).
- **3.1.2** — `done` — Window-open ingest reads every allowed grant with unread files; Home has no Index now block (`HomeRazor_HasNoIngestBlock`, `AppXaml_StartsIngestWhenReady`).

### Epic 3.2 — Watch and scan — `done`

- **3.2.1** — `done` — Every shell diffs granted reader vs `checkpoints.db` on open/resume; Windows, Mac Catalyst, and real Android directories add one `FileSystemWatcher` per parent root; iPhone and `content://` grants construct no live watcher.
- **3.2.2** — `done` — iPhone walks granted folders on foreground resume and diffs `checkpoints.db` (`ForegroundScanService` diff tests pass).
- **3.2.3** — `done` — Rename updates alias without re-embedding when bytes are unchanged; delete retains vector with tombstone and `path_live = 0` when no alias remains.

### Epic 3.3 — Crash cursor & transactional op-log — `partial`

- **3.3.1** — `partial` — Persist ingest cursor progress and local sync op-log (`INSERT`, `DELETE`, `PIN`, `UNPIN`) **atomically in the same SQLite `checkpoints.db` transaction** (transactional outbox table replacing the non-transactional flat file that could drop unsent lines on crash). Done when mid-ingest kills resume cleanly without re-indexing finished files and zero op-log entries are lost across crash boundaries. **Re-opened (ADR 0020):** flat-file op-log write outside the SQLite transaction can lose entries on crash.

### Epic 3.4 — Indexing, reconciliation, and mobile perf closures — `partial`

*(Folded from prior Phase Three Addendum `A.2.*` and Repair `R.1`, preserving all Task IDs.)*

- **A.2.2** — `done` — Shrink removes obsolete ZVec row and appends `DELETE` only when `AnyLivePath(contentId)` is false.
- **A.2.3** — `done` — Parent grant file types win over replaced children without merging (`TryAddGrant_ParentTextOnly_KeepsText`).
- **A.2.4** — `done` — `encoder_hash` stored on vector rows and `checkpoints.db`; mismatch repairs via `Reading` → `TryDelete` → re-embed → `Finished`, hidden during repair.
- **A.2.5** — `done` — Built-in skip classes locked (`Makefile`, `.git`, `.pem`, `package-lock.json`).
- **A.2.6** — `done` — `fts_key` uses `ZVecFtsIndexParam` (`TextSchema_FtsKey_UsesFtsIndexParam`); legacy schema rebuilds cleanly.
- **A.2.7** — `done` — Model download reaching Ready triggers `IngestGrantedTextAsync` once (`TextModelReadyIngest_ReadGrantsAsync_CallsIngest`).
- **A.2.8** — `done` — `IIdleDetectorService` gates ingest without dropping deferred files (`Idle_RunsIngest_BusyDefers`).
- **A.2.9** — `partial` — Real **Android ARM (`android-arm64`)** hardware performance, quantization (`U9`: `Q8_0` vs `Q5_K_M`/`Q4_K_M`), disk (`U1`), and RSS (`U2`) gate. Must benchmark **diverse** vectors at 10k/100k scale and real `llama.cpp` `n_ubatch = 2048` on a physical `android-arm64` device (NOT `android-x64` emulator, NOT 1,000 identical vectors), meeting [performance.md](performance.md) mobile targets and establishing measured Minimum & Recommended mobile RAM. Done when real `android-arm64` numbers pass and are recorded in [performance.md](performance.md). **Re-opened (ADR 0020):** prior pass ran 1,000 identical vectors on an `x86_64` PC emulator.
- **A.2.10** — `done` — Shared-byte aliases in `ingest_chunk_path` share one vector and one op-log `INSERT`, refcounted on delete.
- **A.2.11** — `partial` — Single search pipeline with in-query `path_live`/`encoder_hash`/`grant_path` filters, bounded 64-id `ReconcilePending` before text, picture, and audio searches, RRF `k=60`, and per-path collapse. `Reconcile` in both `ZVecTextVectorIndex` and `ZVecMediaVectorIndex` must: (a) open existing collections before reconciling (`OpenExistingCollections()`), (b) fetch with `includeVector: true` so vectors are never wiped on `Update`, (c) check `.IsSuccess` before removing pending rows, and (d) resolve each `content_id`'s true per-row `grant_path` and modality `encoder_hash` from `checkpoints.db`. Done when cold-start media reconcile, multi-grant text reconcile, vector preservation across updates, and picture/audio pre-search reconcile are locked by integration tests. **Re-opened (ADR 0020):** both indexes fetched `includeVector: false` before `Update`, `ZVecMediaVectorIndex` skipped `OpenExistingCollections()`, `TextSearchService` stamped `grants.FirstOrDefault()?.Path`, and media search skipped reconcile.
- **A.2.12** — `partial` — Unified grant membership (`grant_path` equals the enumerating grant root, including Android `content://` tree URIs) used consistently on ingest, reconcile, and search across text, picture, and audio. Remove the broken `ScopeGrantPolicy.IsInsideGrant` path-prefix post-filter in `AudioSearchService`. Done when Android `content://` document URIs pass ingest, reconcile, and text/picture/audio search without path-prefix failures. **Re-opened (ADR 0020):** `AudioSearchService.cs:62` post-filters on `SourcePath` and `ReconcilePending` corrupts multi-grant `grant_path`.
- **A.2.13** — `done` — Byte-change edits retire old aliases, delete unshared old vectors, preserve short/pinned width rules, and recover on crash.
- **A.2.14** — `done` — `KeywordFold` (NFKC, Arabic diacritics/tatweel/alef normalization, single-char Han tokens, raw card display).
- **A.2.15** — `done` — In-query `grant_path` filter before the 64-item raw cap (`Search_GrantFilter_DoesNotPromiseTwenty`).
- **A.2.16** — `done` — Digits-heavy non-code spans route to `bm25_only` in `checkpoints.db`; code stays dense.
- **A.2.17** — `done` — Generated dataset-folder skip (`≥300` direct media files, `≥70%` 32-hex/UUID/12+ digits, never skips grant root).
- **A.2.18** — `done` — Cloud-only dehydrated files skipped without downloading (`CloudFile_NotLocal_NotIndexed`).
- **R.1** — `done` — Fifteen-second cursor-only retry clock with configurable Preferences delay (1–60 min, default 5), 80 °C GPU thermal pause without unloading text encoder, and `/activity` status tracking (`LastRunRepairTests`).

---

## Phase 4 — Cross-modal vision, video frames, and OCR contracts — `partial`

True unified 768-d multimodal vision embeddings (gated by hard spike `4.0.1`), video frame sampling, and retrieval-first OCR contracts.

### Epic 4.0 — Cross-modal scientific verification spike — `not-started`

- **4.0.1** — `not-started` — **Hard gate before Epics 4.1, 4.2, 5.1, or 6.2 can close.** Fix `native/recall_embed.c` so `recall_embed_vision_embed` and `recall_embed_audio_embed` evaluate `mtmd` projected tokens **through the Gemma 4 transformer** (`mtmd_helper_eval_chunks` / `llama_decode` + mean pooling + 512→768 projection) instead of pooling raw pre-transformer tokens and zero-padding columns `512..767`. Verify non-zero signal across all 768 dimensions AND pass a real cross-modal retrieval check (≥30 real text→image and ≥15 real text→audio queries in English and Arabic with distractors, proving genuine cross-modal Recall@5 / Recall@10 — matching the cross-modal capability Google AI Edge Gallery demonstrates). If vendored `llama.cpp` `b11455` requires an upstream patch for non-causal `mtmd` pooling, document and land that exact fix in this spike. Done when non-zero 768-d embeddings and real text→image + text→audio cross-modal retrieval pass.

### Epic 4.1 — Vision — `partial`

- **4.1.1** — `partial` — Waits on `4.0.1`. Download `mmproj-embeddinggemma-2-Q8_0.gguf` (`embeddinggemma-2-vision`, SHA-256 in `appsettings.json`) on first picture/video use, produce **true transformer 768-d embeddings** in the shared EmbeddingGemma 2 space, and unload when the pass drains (never resident with OCR or audio outside budget). Done when waiting/download states work and produced vectors pass `4.0.1` alignment and non-zero 768-d checks. **Re-opened (ADR 0020):** currently produces zero-padded 512-d pre-transformer tokens.
- **4.1.2** — `partial` — Waits on `4.0.1`. Store true 768-d picture embeddings in `items_image` (`embedding`, FTS `words` with `DefaultOperator.Or`, `path_live`, `encoder_hash`, `grant_path`, unset `start_seconds`/`end_seconds`). Fix `ZVecMediaVectorIndex.TrySetWordsCore` so OCR word updates succeed regardless of whether the picture lives in `items_image` or `items_image_old`. Done when picture rows store true 768-d vectors and `TrySetWordsCore` updates both long and `_old` collections. **Re-opened (ADR 0020):** zero-padded vectors + `TrySetWordsCore` hardcoded to `items_image` only.
- **4.1.3** — `partial` — Waits on `4.0.1`. Find supports **both** text→picture/video dense cross-modal search AND picture-to-picture search (`Search with a picture` / `ابحث بصورة`), reconciling pending deletes/edits before searching (`A.2.11`). Done when a text query finds a wordless photo by visual meaning AND a picture query retrieves visually similar photos without needing the SHA-256 `PictureExactFile.Promote` hack. **Re-opened (ADR 0020):** cross-modal text→picture search was disabled to hide broken vectors.

### Epic 4.2 — Video frames — `partial`

- **4.2.1** — `partial` — Waits on `4.0.1`. Sample one JPEG frame every 2 seconds via platform sampler (`WindowsClip_Anthem_FramesAtZeroTwoFour` green on Windows 11+; `AndroidVideoFrameSampler`, `AppleVideoFrameSampler`) and embed into `items_video` with **true transformer 768-d vectors** so text and picture queries find video moments directly. Done when sampled frames store true 768-d vectors and a text query retrieves a matching video moment by meaning. **Re-opened (ADR 0020):** currently stores zero-padded pre-transformer vectors.
- **4.2.2** — `done` — Frames of one video collapse to one file card via `Collapse.EarliestStart` (max RRF; tie keeps earlier start).

### Epic 4.3 — OCR for English and Arabic — `partial`

Delivered with real lightweight ONNX sessions by Epic 6.3. When `6.3.1` and `6.3.3` are `done`, tasks `4.3.2`, `4.3.3`, and `4.3.5` move to `done`.

- **4.3.2** — `partial` — OCR scanned PDF pages and printed text in images for fast keyword search while preserving the image's cross-modal vision vector. Done when real scanned Arabic & English PDFs and printed-text photos are found by keyword search via `6.3.1` + `6.3.3`.
- **4.3.3** — `partial` — Ship lightweight, fast ONNX OCR models for English/European Latin and Arabic, with model URLs, file names, and SHA-256 hashes unified cleanly in configuration (resolving the `appsettings.json` vs hardcoded `OcrModelFiles.cs` split). Done when English and Arabic scanned pages pass the retrieval-first gate in `6.3.3`.
- **4.3.4** — `done` — v1 ships no Chinese or Hindi OCR reader (`OcrPack_HasNoChineseOrHindi`); those stay v1.5.
- **4.3.5** — `partial` — OCR sessions **explicitly unload** whenever a media/audio encoder opens (and on idle/dispose), never remaining resident simultaneously with vision or audio encoders. Done when `OcrEngine_Dispose_UnloadsThreeSessions`, `Ocr_NotLoadedDuringAudioEmbed`, and scheduler handoff tests lock zero concurrent residency (resolving the 2-minute `OcrIdleUnload` overlap in `OnnxOcrEngine.cs:32`).

---

## Phase 5 — Audio, transcripts, and text-layer PDFs — `partial`

Audio embeddings (desktop-first in v1; mobile audio waits on mobile RSS proof), sibling transcripts, and text-layer PDF patching.

### Epic 5.1 — Audio files — `partial`

- **5.1.1** — `partial` — Waits on `4.0.1`. When audio is enabled, download shared `mmproj-embeddinggemma-2-Q8_0.gguf` (`embeddinggemma-2-audio`), embed **true transformer 768-d audio vectors** into `items_audio`, and unload in `finally`. **Mobile audio (740M) stays desktop-only in v1.0** until real `android-arm64` RSS passes (`A.2.9`). Done when true 768-d audio vectors are stored, unloaded cleanly, no mic control exists, and mobile audio gating matches measured RSS. **Re-opened (ADR 0020):** currently stores zero-padded pre-transformer vectors and lacks mobile RSS gating.
- **5.1.2** — `done` — Zero speech-to-text / ASR package anywhere in the solution.
- **5.1.3** — `partial` — Waits on `4.0.1`. Audio files and video soundtracks decode to 16 kHz mono PCM (`WindowsM4a_Is16kMono`, `WindowsSoundtrack_Talk_Is16kHz`, `AndroidCompressed_Tone_Is16kHz` green) in 11,200 ms windows (5,600 ms hop, short tail extends last window) and embed **true transformer 768-d vectors** into `items_audio` / `items_video`. Done when decoded windows store true 768-d cross-modal vectors and collapse per file via `Collapse.EarliestStart`. **Re-opened (ADR 0020):** currently stores zero-padded pre-transformer vectors.
- **5.1.4** — `partial` — Waits on `4.0.1`. Support both audio-file query (`Search with an audio file` / `ابحث بملف صوتي`) and cross-modal text→audio dense search, reconciling pending edits/deletes before searching (`A.2.11`) and using stored `grant_path` without the broken `ScopeGrantPolicy.IsInsideGrant` post-filter (`A.2.12`). Done when audio-query and text→audio queries work across grants including Android `content://` URIs. **Re-opened (ADR 0020):** broken embeddings, missing reconcile, and broken `content://` post-filter.

### Epic 5.2 — Sibling transcript files — `partial`

- **5.2.1** — `done` — Attach sibling `.srt`, `.vtt`, `.sbv`, `.ass`, `.ssa`, `.ttml` (including language-tagged variants) to their matching media item (`TranscriptWords_OpenMediaFile`).
- **5.2.2** — `done` — Never index sibling transcripts as standalone documents and never read embedded media caption tracks (`Caption_Srt_IsSkippedBeforeDecoding`, `EmbeddedCaption_NotRead`).
- **5.2.3** — `done` — Multiple language sibling transcripts append in UTF-8 byte name order (`TranscriptWords_MultipleLanguages_AppendInNameOrder`).
- **5.2.4** — `partial` — Opening an audio or video hit seeks to the winning row's `start_seconds` inside `ResultModal` / `CommunityToolkit.Maui.MediaElement`. Done when real media playback seeks cleanly on both Windows and Android (launcher fallback documented where external apps ignore seek).

### Epic 5.3 — PDF text layer — `done`

*(Status bug fixed: parent was previously mislabeled `partial | 100` while its sole child `5.3.1` was `done | 100`.)*

- **5.3.1** — `done` — Extract text-layer PDFs via PdfPig 0.1.16 (`ContentOrderTextExtractor.GetText` + `PdfTextOrder` for Arabic presentation forms), patch via `DocumentPatchPlanner` (2,048 target, page & char spans on `ingest_chunk`, `:patch-v3`), queue broken-Arabic `NeedsOcr` pages in `ocr_page` (`RealPdf_Ingest_WritesChunkSpans` green).

---

## Phase 6 — Offline MRL age-tiering, cross-modal search, and retrieval-first OCR — `partial`

Working production MRL age-tiering validated offline, true unified cross-modal search, and fast lightweight Arabic/English OCR.

### Epic 6.1 — Move old pictures, video, and audio — `partial`

- **6.1.1** — `done` — Preferences stores age cutoff of 2, 5, or 7 years (default 2) and rejects any other value.
- **6.1.2** — `partial` — **Redesigned (ADR 0020):** Delete hardcoded `D:\A_S\Recall_DemoData\recall_demo_dataset` from `Recall.Core` (`AgeCutCorpus.cs`). Move MRL Recall@10 validation **offline** into `tools/mrl-eval` and `tests/Recall.CorpusTests` on a real corpus (`N ≥ 200+` items per modality, distinct queries ≠ stored items, real 768-d vectors after `4.0.1`), evaluating both **768d→512d** and **768d→256d** (≤5 pt Recall@10 drop). Production enables age-shortening automatically for any pinned model SHA-256 certified by the offline gate (and fails closed for uncertified hashes). Atomic order: insert short row in `_old`, `MoveLiveAliases` in `checkpoints.db`, `TryDelete` long row; younger mtime never regrows; missing mtime stays long. Done when hardcoded dev path is deleted, offline `tools/mrl-eval` certifies pinned hashes on real data, and production age-shortening executes end-to-end on real user devices.
- **6.1.3** — `partial` — Pinned items stay at 768d (regrowing present files when pinned; missing files stay put; unpinning an old file shrinks back to `_old` when the model hash is offline-certified). Done when pin/unpin flows work cleanly against the offline-certified `6.1.2` decision.

### Epic 6.2 — Unified cross-modal search across ages — `partial`

- **6.2.1** — `partial` — Waits on `4.0.1`, `2.3.1`, `A.2.11`, `A.2.12`. One text query embeds once to 768-d (L2-normalized), cuts to 512-d (or 256-d if cleared) for `items_text` and `_old` media collections, and queries full 768-d on recent `items_image`, `items_video`, and `items_audio` — fusing dense cross-modal hits with BM25 `OR` hits (notes, OCR words, sibling transcripts) via unweighted RRF (`k=60`) inside per-modality groups (`GroupCap = 20`). Picture and audio queries likewise search long + `_old` collections with pending reconcile. Done when a natural-language Arabic or English text query retrieves relevant notes, wordless photos, video frames, audio clips, OCR'd scans, and captioned media across both age tiers. **Re-opened (ADR 0020):** previously barred text queries from dense-searching media.
- **R.2** — `done` — Picture/audio picks trigger Find immediately with 45 s timeout, grouped modality results on Home (`GroupCap = 20`), and View/Play inside `ResultModal` (`LastRunRepairTests`).
- **R.3** — `partial` — Keep BM25 token highlights and separate capped media buckets on Home, **and retire the `PictureExactFile.Promote` SHA-256 rank-1 hack** once `4.0.1` + `4.1.3` prove real cross-modal/visual retrieval finds exact and visually similar images organically. **Re-opened (ADR 0020):** `PictureExactFile.Promote` was a band-aid over broken zero-padded vision embeddings.

### Epic 6.3 — Lightweight retrieval-first OCR runtime & ingest order — `partial`

- **6.3.1** — `partial` — **Re-opened & redesigned (ADR 0020):** Lift the old `canon.md` model/resize freeze. Keep ONNX OCR models **lightweight and fast** (no heavy transcription-grade weights). Diagnose and fix the root cause of 63.9% Arabic CER (preprocessing/CTC/RTL/model evaluation), drop 8.7 MP `MaxSide = 4000` to a fast detector size, eliminate wasteful unconditional double-reads on every line, wire hardware execution providers (DirectML on Windows with adapter selection, NNAPI on Android, CoreML on Apple) behind a clean CPU fallback, unify OCR model pins/hashes in config, and enforce explicit session unload before media/audio encoders load (`4.3.5`). Done when lightweight Arabic + English ONNX OCR runs fast on real pages, unloads cleanly before media/audio, and passes `6.3.3`.
- **6.3.2** — `done` — Model-grouped ingest scheduler drains text → media → OCR passes with bounded slices, search preemption, and burst coalescing (`Scheduler_SwitchesModelOncePerPass`, `Scheduler_BurstOf50Events_OneOpen`).
- **6.3.3** — `partial` — **Redesigned (ADR 0020):** Retrieval-first OCR gate on real Arabic, English, and European-Latin scans + phone captures (with fixed Spanish table ground truth in `tools/fetch-ocr-golden.ps1`). Replaces the publishing-grade 5% WER/CER bar with: (a) **Keyword/phrase retrieval Recall@5 ≥ 85%** on scanned Arabic and English pages, (b) **Throughput ≤ 1.5 s/page on desktop CPU** (faster with GPU EP) and measured real `android-arm64` time, and (c) **Sanity CER ceiling (e.g., ≤ 25% mean per script)** so broken gibberish like 63.9% Arabic CER always fails. Done when the real 84-page corpus passes all three bars and results are recorded in [performance.md](performance.md).

---

## Phase 7 — Scientific proofs and local builds — `partial`

Honest branch tests, real runtime zero-egress proof, real 7-language retrieval corpus, verified builds, and Android 16 KB alignment.

### Epic 7.1 — Honest tests, egress audit, and golden retrieval — `partial`

- **7.1.1** — `partial` — Unit-test every decision branch across ports, policies, search, reconcile, memory warnings, and OCR with honest assertions (≥70% line coverage floor), and fix the pre-existing `.cursor/skills/...` → `.agents/skills/...` path bug in `tests/Recall.UnitTests/DocsSiteTests.cs`. Done when `Recall.UnitTests` and `Recall.Maui.UnitTests` pass cleanly including `DocsSiteTests`.
- **7.1.2** — `partial` — Crash recovery + **real runtime zero-egress audit** (ADR 0020): (a) `BannedSymbols.txt` static compile ban on `Recall.Core` & `Recall.UI`, (b) `CrashRestart_ResumesFromCheckpoint` verifying zero lost chunks and zero lost transactional SQLite op-log entries (`3.3.1`), and (c) an **automated OS-level network capture** during end-to-end Windows ingest + search after model download proving **0 non-loopback packets/connections** across the entire process (including WebView2 and native DLLs), plus Android airplane-mode verification. Done when all three pass.
- **7.1.3** — `not-started` — **Redesigned (ADR 0020):** Real multilingual and cross-lingual golden retrieval gate in `tests/Recall.CorpusTests` (powered by `tools/corpus-builder`). Canonical v1.0 language set per ADR 0008: **Arabic, English, French, German, Spanish, Dutch, and Portuguese** (`N ≥ 200–500` distractor documents, **paraphrased & cross-lingual queries** — never verbatim first sentences, never 7-doc Recall@10). Done when every language passes Recall@10 ≥ 80% with cross-language spread ≤ 5 points and the limit is not relaxed on failure.

### Epic 7.2 — Verified builds and Android 16 KB alignment — `partial`

- **7.2.1** — `partial` — Produce and run verified v1.0 shells on **Windows (`win-x64`)** and **real Android ARM (`android-arm64`)**, plus WSL/Docker `Recall.UnitTests` for `linux-x64`. Keep `ios-arm64` and `maccatalyst-arm64` compiling green on `.github/workflows/apple-compile.yml` (explicitly documented as compile-verified until physically tested). Packages contain zero `.gguf` and zero `.onnx` files. Done when verified `win-x64` and real `android-arm64` builds pass end-to-end with RAM warnings, cross-modal search, and zero bundled weights. **Re-opened (ADR 0020):** previous pass did not verify real `android-arm64` runtime memory/search after the 2048 context fix.
- **7.2.2** — `done` — Crash reports stay strictly local on device (`U3` closed local-only; `CrashPackage_IsNotReferenced` locks zero remote crash SDKs).
- **7.2.3** — `done` — All four MAUI targets link in-process `recall_embed` (`llama.cpp` `b11455` / `abeada3`) with no `Tokenizers.DotNet`.
- **7.2.4** — `not-started` — Rebuild in-house `ZVec.NET` (`D:\A_S\AdamSystems.ZVec.NET`) so `libzvec_c_api.so` load segments are **16 KB page-aligned** (`≥ 16384`, resolving Android warning `XA0141` and Android 15+ / Google Play compatibility). **Hard gate for Android v1.0 release (`P.2.2`, `P.2.5`).** Done when `Libzvec_LoadAlign_Is16384` passes.

---

## Phase 8 — Public proof and distribution — `partial`

*(Folded from prior Launch Addendum `P.*`, preserving all Task IDs.)*

Rules: `.github/workflows/apple-compile.yml` is the sole GitHub Actions workflow (Apple compile only); no self-updater or update-check network call; no star-count gates; no competitor comparison tables; every claim in README and release notes must be true on publish day.

### Epic P.1 — Story — `partial`

- **P.1.1** — `partial` — Honest README synced to ADR 0020 (value proposition, honest "What it can do today" vs "What v1.0 will do", CI workflow truth, `ZVec.NET` feed note, Android 16 KB gate, and Minimum/Recommended RAM section). Done when measured Minimum/Recommended RAM numbers (`U2`) and verified benchmark citations are filled in with zero unsourced claims. **Re-opened (ADR 0020):** previous README contained CI, 16 KB, and mobile-readiness contradictions.
- **P.1.2** — `not-started` — Unedited ≤30 s real Find demo (`docs/media/demo-text-search.gif`) plus cross-modal media Find demo once `4.0.1` + `6.2.1` land, embedded in README.
- **P.1.3** — `not-started` — GitHub repo metadata: value-proposition About line, topics (`semantic-search`, `on-device`, `local-first`, `embeddings`, `embeddinggemma`, `llama-cpp`, `maui`, `dotnet`, `arabic`, `rtl`, `android`, `ios`), and one pinned Discussion.

### Epic P.2 — Installable proof — `not-started`

- **P.2.1** — `not-started` — Preview release `v0.1.0`: `Recall-v0.1.0-win-x64.zip` (no bundled weights, first-run download, four required release-note headings including `Updates are new downloads. Recall checks for nothing.`).
- **P.2.2** — `not-started` — Android release `Recall-vX.Y.Z-android-arm64.apk`. **Gated on `7.2.4` (16 KB `libzvec_c_api.so` alignment) and `A.2.9` (real `android-arm64` proof).** Done when APK installs cleanly on a real Android device from release page with notes row.
- **P.2.3** — `not-started` — Unsigned Mac Catalyst `.app.zip` attached to release once Mac build is verified.
- **P.2.4** — `not-started` — Winget manifest (`Recall.read`, after `P.2.1`) and Homebrew cask (`.github/homebrew/recall.rb`, after `P.2.3`).
- **P.2.5** — `not-started` — **v1.0.0 release gate.** Cannot publish until `4.0.1`, `2.2.1`, `2.2.5`, `2.3.1`, `3.3.1`, `A.2.9`, `A.2.11`, `A.2.12`, `6.1.2`, `6.2.1`, `6.3.1`, `6.3.3`, `7.1.1`, `7.1.2`, `7.1.3`, `7.2.1`, and `7.2.4` are all `done` with zero stubs/fakes in production and linked OCR, MRL, egress, and 7-language retrieval reports.

### Epic P.3 — Reach & contributor buildability — `partial`

- **P.3.1** — `partial` — Launch post drafts in `docs/launch-posts.md` aligned verbatim with `P.2.1` release notes and honest limits.
- **P.3.2** — `partial` — Contribution surface (`CONTRIBUTING.md`, issue templates) plus **publishing in-house `ZVec.NET` to NuGet or a public GitHub Packages feed** so external contributors can actually run `dotnet build`. Done when templates exist and a clean clone outside the developer machine builds cleanly. **Re-opened (ADR 0020):** external builds currently fail without the private local `ZVec.NET` feed.
- **P.3.3** — `done` — README Roadmap links directly to `docs/plan.md`.

### Epic P.4 — Trust — `done`

- **P.4.1** — `done` — Zero growth machinery inside the app (no updater, counter, or remote telemetry; README privacy claims match `docs/privacy.md`).

---

## Progress

Counted 10 Dec 2026 (Audit Reset — ADR 0020). This is the only progress table.

| | Status | Percent |
|---|---|---|
| **Phase 1 — Shell** | `partial` | 94 |
| **Epic 1.1 — Solution** | `partial` | 83 |
| 1.1.1 | `done` | 100 |
| 1.1.2 | `partial` | 50 |
| 1.1.3 | `done` | 100 |
| **Epic 1.2 — Screens that can ship** | `done` | 100 |
| 1.2.1 | `done` | 100 |
| 1.2.2 | `done` | 100 |
| 1.2.3 | `done` | 100 |
| **Epic 1.3 — This device** | `done` | 100 |
| 1.3.1 | `done` | 100 |
| 1.3.2 | `done` | 100 |
| **Phase 2 — Text search & memory foundation** | `partial` | 86 |
| **Epic 2.1 — Model download** | `done` | 100 |
| 2.1.1 | `done` | 100 |
| 2.1.2 | `done` | 100 |
| 2.1.3 | `done` | 100 |
| **Epic 2.2 — Text embed, memory budget, and index** | `partial` | 83 |
| 2.2.1 | `partial` | 50 |
| 2.2.2 | `done` | 100 |
| 2.2.3 | `done` | 100 |
| 2.2.4 | `done` | 100 |
| 2.2.5 | `partial` | 50 |
| 2.2.6 | `done` | 100 |
| **Epic 2.3 — Query text & hybrid integrity** | `partial` | 75 |
| 2.3.1 | `partial` | 50 |
| 2.3.2 | `done` | 100 |
| **Phase 3 — Folders, resilience, and indexing closures** | `partial` | 92 |
| **Epic 3.1 — Grants** | `done` | 100 |
| 3.1.1 | `done` | 100 |
| 3.1.2 | `done` | 100 |
| **Epic 3.2 — Watch and scan** | `done` | 100 |
| 3.2.1 | `done` | 100 |
| 3.2.2 | `done` | 100 |
| 3.2.3 | `done` | 100 |
| **Epic 3.3 — Crash cursor & transactional op-log** | `partial` | 50 |
| 3.3.1 | `partial` | 50 |
| **Epic 3.4 — Indexing, reconciliation, and mobile perf closures** | `partial` | 92 |
| A.2.2 | `done` | 100 |
| A.2.3 | `done` | 100 |
| A.2.4 | `done` | 100 |
| A.2.5 | `done` | 100 |
| A.2.6 | `done` | 100 |
| A.2.7 | `done` | 100 |
| A.2.8 | `done` | 100 |
| A.2.9 | `partial` | 50 |
| A.2.10 | `done` | 100 |
| A.2.11 | `partial` | 50 |
| A.2.12 | `partial` | 50 |
| A.2.13 | `done` | 100 |
| A.2.14 | `done` | 100 |
| A.2.15 | `done` | 100 |
| A.2.16 | `done` | 100 |
| A.2.17 | `done` | 100 |
| A.2.18 | `done` | 100 |
| R.1 | `done` | 100 |
| **Phase 4 — Cross-modal vision, video frames, and OCR contracts** | `partial` | 55 |
| **Epic 4.0 — Cross-modal scientific verification spike** | `not-started` | 0 |
| 4.0.1 | `not-started` | 0 |
| **Epic 4.1 — Vision** | `partial` | 50 |
| 4.1.1 | `partial` | 50 |
| 4.1.2 | `partial` | 50 |
| 4.1.3 | `partial` | 50 |
| **Epic 4.2 — Video frames** | `partial` | 75 |
| 4.2.1 | `partial` | 50 |
| 4.2.2 | `done` | 100 |
| **Epic 4.3 — OCR for English and Arabic** | `partial` | 63 |
| 4.3.2 | `partial` | 50 |
| 4.3.3 | `partial` | 50 |
| 4.3.4 | `done` | 100 |
| 4.3.5 | `partial` | 50 |
| **Phase 5 — Audio, transcripts, and text-layer PDFs** | `partial` | 78 |
| **Epic 5.1 — Audio files** | `partial` | 63 |
| 5.1.1 | `partial` | 50 |
| 5.1.2 | `done` | 100 |
| 5.1.3 | `partial` | 50 |
| 5.1.4 | `partial` | 50 |
| **Epic 5.2 — Sibling transcript files** | `partial` | 88 |
| 5.2.1 | `done` | 100 |
| 5.2.2 | `done` | 100 |
| 5.2.3 | `done` | 100 |
| 5.2.4 | `partial` | 50 |
| **Epic 5.3 — PDF text layer** | `done` | 100 |
| 5.3.1 | `done` | 100 |
| **Phase 6 — Offline MRL age-tiering, cross-modal search, and retrieval-first OCR** | `partial` | 67 |
| **Epic 6.1 — Move old pictures, video, and audio** | `partial` | 67 |
| 6.1.1 | `done` | 100 |
| 6.1.2 | `partial` | 50 |
| 6.1.3 | `partial` | 50 |
| **Epic 6.2 — Unified cross-modal search across ages** | `partial` | 67 |
| 6.2.1 | `partial` | 50 |
| R.2 | `done` | 100 |
| R.3 | `partial` | 50 |
| **Epic 6.3 — Lightweight retrieval-first OCR runtime & ingest order** | `partial` | 67 |
| 6.3.1 | `partial` | 50 |
| 6.3.2 | `done` | 100 |
| 6.3.3 | `partial` | 50 |
| **Phase 7 — Scientific proofs and local builds** | `partial` | 50 |
| **Epic 7.1 — Honest tests, egress audit, and golden retrieval** | `partial` | 33 |
| 7.1.1 | `partial` | 50 |
| 7.1.2 | `partial` | 50 |
| 7.1.3 | `not-started` | 0 |
| **Epic 7.2 — Verified builds and Android 16 KB alignment** | `partial` | 63 |
| 7.2.1 | `partial` | 50 |
| 7.2.2 | `done` | 100 |
| 7.2.3 | `done` | 100 |
| 7.2.4 | `not-started` | 0 |
| **Phase 8 — Public proof and distribution** | `partial` | 29 |
| **Epic P.1 — Story** | `partial` | 17 |
| P.1.1 | `partial` | 50 |
| P.1.2 | `not-started` | 0 |
| P.1.3 | `not-started` | 0 |
| **Epic P.2 — Installable proof** | `not-started` | 0 |
| P.2.1 | `not-started` | 0 |
| P.2.2 | `not-started` | 0 |
| P.2.3 | `not-started` | 0 |
| P.2.4 | `not-started` | 0 |
| P.2.5 | `not-started` | 0 |
| **Epic P.3 — Reach & contributor buildability** | `partial` | 67 |
| P.3.1 | `partial` | 50 |
| P.3.2 | `partial` | 50 |
| P.3.3 | `done` | 100 |
| **Epic P.4 — Trust** | `done` | 100 |
| P.4.1 | `done` | 100 |
| **All epics** | `partial` | 72 |

## Behavior matrix (Target v1.0 Contract After ADR 0020 Fixes)

Find after the operation. One card per live path. Home groups hits by modality with at most 20 cards per group (`RecallIndexCaps.GroupCap`). A shared content id stays visible while any alias is live. Once spike `4.0.1` restores true 768-d cross-modal embeddings, a text query dense-searches text, image, video, and audio in the unified space AND fuses BM25 `OR` hits across notes, OCR words, and sibling transcripts via RRF (`k=60`). Pending reconciles run before text, picture, and audio searches with `includeVector: true` and true per-row grant/hash metadata.

| | Create | Edit | Shrink | Delete | Rename | Age | Pin | Repair |
|---|---|---|---|---|---|---|---|---|
| Text | New ids at 512d in `items_text` + transactional op-log `INSERT`. | Unshared old ids deleted; new ids at 512d. | Same as edit; `DELETE` only when no live path remains. | Vector kept; `path_live = 0`; hidden from Find. | Same hash updates alias only; no re-embed. | Text stays 512d until offline `mrl-eval` clears 256d. | Stays 512d. | `Reading`, delete, same id, `Finished`; hidden until `Finished`. |
| Picture | True 768d transformer vector in `items_image` (`start`/`end` unset); OCR words stored in `words` (long or `_old`). | Short stays short unless pinned; young long stays long; old long writes short when model hash is offline-certified. | Byte change follows edit. | Vector kept; `path_live = 0`; hidden. | Alias only. | UTC last-write; moves to `_old` (512d or certified 256d) when model hash passed offline `tools/mrl-eval`; younger mtime never regrows. | Present file regrows to 768d; unpin shrinks old file when hash is certified. | Same `Reading` rule. |
| Video | True 768d frame vectors (every 2 s) in `items_video`; one card via `Collapse.EarliestStart`. | Same width rule; dropped frames follow refcount delete. | Fewer frames follow edit. | `path_live = 0`; hidden. | Alias only. | All frames move together to `_old` when hash is offline-certified. | All frames stay 768d while pinned. | One repair per frame id. |
| Audio | True 768d 11.2 s / 5.6 s window vectors in `items_audio` (desktop v1 until mobile RSS passes); one card via `Collapse.EarliestStart`. | Same width rule; short tail extends last window. | Fewer windows follow edit. | Aliases retire; `path_live = 0`; hidden. | Alias only. | All windows move together to `_old` when hash is offline-certified. | Same as video. | One repair per window id. |

---

# Version 1.5

## Phase 1 — Sections — `not-started`

The context budget and title prefix stay; headings, tables, and fenced blocks are preserved as structure.

### Epic 1.1 — Structure split — `not-started`

- **1.1.1** — `not-started` — Split long notes on Markdown/HTML headings, fenced blocks, pipe/HTML tables, `pre`/`code` when they fit, and PDF pages with heading breadcrumbs inside `title: {file name} | text:`. Code files split on blank lines inside budget. Chunks are not averaged. Done when a fitting fenced block stays one piece and plain notes keep the rune cut.
- **1.1.2** — `not-started` — Show the heading path on the Find card. Done when an empty heading draws no extra line in Arabic and English.

### Epic 1.2 — Links inside a grant — `not-started`

- **1.2.1** — `not-started` — Keep Markdown/HTML links pointing at files inside the grant (at most three shown on the card); drop `http`/`https`. Done when an out-of-grant link is absent.

## Phase 2 — File details — `not-started`

### Epic 2.1 — Details already in the file — `not-started`

- **2.1.1** — `not-started` — Read EXIF capture time, camera make/model/lens/ISO, and embedded keywords; keywords join word search without adding a separate dense vector. Done when a keyword-free file adds no extra vector.
- **2.1.2** — `not-started` — `FileDetails.KeepPlace` defaults false; coordinates stored locally only when enabled and never sent on network. English `Keep place from the file`. Arabic `احتفظ بالمكان من الملف`.

## Phase 3 — People — `not-started`

EmbeddingGemma does not identify people. `People.FindSameFace` defaults false. No camera-roll capture.

### Epic 3.1 — Same face — `not-started`

- **3.1.1** — `not-started` — Suggest shared faces inside granted folders only when enabled (OpenCV YuNet candidate; max 5 faces per 2 s video frame). Done when switch starts off and ungranted folders are never scanned.
- **3.1.2** — `not-started` — Store face vectors only after an Apache-compatible 256d or 512d ONNX recognizer is pinned and hashed (128d stays forbidden; no InsightFace buffalo weights). Done when 128d throws and no buffalo file is referenced.
- **3.1.3** — `not-started` — Local hidden cluster GUID; user names the person (`Name this person` / `سمّ هذا الشخص`). Done when searching that name returns granted photos in the cluster and GUID never appears on screen.

## Phase 4 — Notes — `not-started`

v1 has no language model. Group labels stay deterministic TF-IDF.

### Epic 4.1 — One local model — `not-started`

- **4.1.1** — `not-started` — **Updated (ADR 0020):** `Notes.Enabled` defaults false. Download one local `Qwen/Qwen3-0.6B` GGUF file (verified Apache-2.0 commit and SHA-256) and run it through the **existing in-process `llama.cpp` runtime** (no ONNX Runtime GenAI, no 3rd ML runtime, unblocking Apple targets alongside Windows/Android). Unload before text, vision, audio, or OCR sessions load. LiteGraph is not a dependency. Done when notes off loads no generative weights and the download request carries no document, vector, face template, or place. English `Notes are off`. Arabic `الملاحظات متوقفة`.

### Epic 4.2 — Entity rows — `not-started`

- **4.2.1** — `not-started` — Local SQLite entity/relation rows merge on file changes when notes are on; notes-off search stays on the existing hybrid path without invoking the generative model.
- **4.2.2** — `not-started` — Notes model never writes group labels (deterministic strongest word + date range + counts stay).

## Progress

| | Status |
|---|---|
| **Phase 1 — Sections** | `not-started` |
| **Epic 1.1 — Structure split** | `not-started` |
| 1.1.1 | `not-started` |
| 1.1.2 | `not-started` |
| **Epic 1.2 — Links inside a grant** | `not-started` |
| 1.2.1 | `not-started` |
| **Phase 2 — File details** | `not-started` |
| **Epic 2.1 — Details already in the file** | `not-started` |
| 2.1.1 | `not-started` |
| 2.1.2 | `not-started` |
| **Phase 3 — People** | `not-started` |
| **Epic 3.1 — Same face** | `not-started` |
| 3.1.1 | `not-started` |
| 3.1.2 | `not-started` |
| 3.1.3 | `not-started` |
| **Phase 4 — Notes** | `not-started` |
| **Epic 4.1 — One local model** | `not-started` |
| 4.1.1 | `not-started` |
| **Epic 4.2 — Entity rows** | `not-started` |
| 4.2.1 | `not-started` |
| 4.2.2 | `not-started` |
| **All v1.5 tasks** | `not-started` |

## Later, not in these phases — `not-started`

- **Device sync (post-v1):** May later indicate a file lives on another of the user's devices without copying raw files. v1 stores only local content IDs, the atomic transactional SQLite op-log (`3.3.1`), and a disabled `ISyncAdapter` stub. Unused `ISecureStorage` is removed from v1 until v1.5 sync/encryption needs it.
- **Group browser (post-v1):** Deterministic labels only (strongest word, date range, counts in user's locale; no LLM).
- **Version 1.5 board:** Separate board above; progress is 0% and stays excluded from the v1 `All epics` total.
- **Browser history, desktop presence, per-file size caps, compressed ZVec indexes:** Out of v1 scope (`features/desktop-presence.md`, `features/file-size-cap.md`, ADR 0005). Compressed ZVec index stays off until a real diverse benchmark proves ~2–3× query speedup without unacceptable recall loss.
