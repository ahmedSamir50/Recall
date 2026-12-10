# ASAP Remediation Queue (Post-Audit — ADR 0020)

Status: active execution queue, 10 Dec 2026.

This queue orders every re-opened and newly added task from [ADR 0020](adr/0020-audit-reset-and-scientific-gates.md) and [plan.md](plan.md) strictly by **dependency and risk**, so foundational native and data-integrity bugs are fixed before higher-level features or benchmarks.

---

## P0 — Do FIRST (Native Foundation & Hard Scientific Gate)

Do not close any Phase 4, 5, or 6 multimodal or mobile task until P0 passes.

### 1. Task `4.0.1` (`not-started`) — Cross-Modal EmbeddingGemma 2 Spike
- **Root defect:** `native/recall_embed.c` (`recall_embed_vision_embed` L640–668, `recall_embed_audio_embed` L537–565, `recall_embed_pool_mtmd_tokens` L66–112) stops after `mtmd_encode_chunk` (raw pre-transformer projector tokens, stride `512`) and zero-pads columns `512..767` with `0.0f`. It never runs the Gemma 4 transformer or 512→768 output projection.
- **Required change:**
  1. Evaluate `mtmd` projected image and audio chunks through the Gemma 4 transformer (`mtmd_helper_eval_chunks` / `llama_decode` + mean pooling + 512→768 projection) in vendored `llama.cpp` `b11455` (`abeada3`). Patch `mtmd` non-causal pooling if `b11455` requires it.
  2. Verify non-zero signal across all 768 dimensions (L2 norm = 1.0, trailing 256 dims non-zero).
  3. Run a real cross-modal retrieval spike: **≥30 real text→image** and **≥15 real text→audio** queries in English and Arabic with distractors, proving genuine cross-modal Recall@5 / Recall@10.
- **Done when:** Non-zero 768-d vectors and real cross-modal text→image + text→audio retrieval pass.

### 2. Task `2.2.1` (`partial`, re-opened) — 2048 Context Budget, Mobile RAM Probes & User RAM Warnings
- **Root defect:** `native/recall_embed.c` (L169–171) hardcodes `n_ctx = n_batch = n_ubatch = 7680` → ~1.41 GiB compute scratch → 1.81 GB declared / 2.68 GB observed floor (`MemoryBudgetOptions.cs:7`, ADR 0016), while `ProcessMemoryBudget.cs:23` uses `GC.GetGCMemoryInfo().TotalAvailableMemoryBytes` (app heap cap on Android). Phones hit `BelowMinimum` and 8 GB laptops drop to `Tight` (media skipped) after 1 large file.
- **Required change:**
  1. Cap default/mobile `n_ctx = n_batch = n_ubatch = 2048` in `native/recall_embed.c` (matching `DocumentPatchPlanner` target; optional higher desktop tier ≥16 GB only if measured). Re-measure compute scratch and update `MemoryBudgetOptions`.
  2. Replace `GC.GetGCMemoryInfo()` on mobile with real OS available-memory probes (`ActivityManager.MemoryInfo` on Android, `os_proc_available_memory()` on iOS).
  3. Flag, document, and display clear **Arabic and English Minimum & Recommended RAM warnings** on all devices (stating what degrades or pauses below recommended/minimum).
- **Done when:** `n_ubatch = 2048` cuts scratch on real hardware, real mobile RAM probes replace GC heap caps, and bilingual Minimum/Recommended RAM warnings are wired and tested.

---

## P1 — Do SECOND (Silent Data-Corruption, Search & Broken-Test Bugs Live Today)

### 3. Tasks `A.2.11` & `A.2.12` (`partial`, re-opened) — Fix ZVec `Reconcile` & Android `content://` Search
- **Root defects:**
  - `src/Recall.Adapters/Indexing/ZVecTextVectorIndex.cs` (L176–189) & `ZVecMediaVectorIndex.cs` (L277–287) fetch with `includeVector: false` before calling `collection.Update(...)` without checking `.IsSuccess` (risking silent vector wipe / dropped updates).
  - `ZVecMediaVectorIndex.ReconcileCore` (L275) iterates only already-opened `collections.Values` and never calls `OpenExistingCollections()`, making cold-start media reconciliation a silent no-op.
  - `src/Recall.Core/Search/TextSearchService.cs` (L52–60, L287–288) stamps `grants.FirstOrDefault()?.Path` across all pending rows, corrupting multi-grant `grant_path`.
  - `PictureSearchService.cs` and `AudioSearchService.cs` never reconcile pending deletes/edits before searching.
  - `AudioSearchService.cs` (L62) post-filters with `ScopeGrantPolicy.IsInsideGrant`, breaking Android `content://` document URIs.
- **Required change:**
  1. Fetch `includeVector: true` in both `Reconcile` implementations and verify `.IsSuccess` before removing `pending_reconcile` rows.
  2. Call `OpenExistingCollections()` in `ZVecMediaVectorIndex.ReconcileCore`.
  3. Look up each `content_id`'s true `grant_path` and modality `encoder_hash` from `checkpoints.db`.
  4. Run bounded `ReconcilePending` before `PictureSearchService.FindAsync` and `AudioSearchService.FindAsync`.
  5. Remove the broken `ScopeGrantPolicy.IsInsideGrant` post-filter from `AudioSearchService.cs` (rely on in-query `grant_path`).
- **Done when:** Integration tests prove vector preservation across `Reconcile`, cold-start media reconcile, multi-grant text/media reconcile, pre-search media reconcile, and Android `content://` audio/picture queries.

### 4. Task `2.3.1` (`partial`, re-opened) — BM25 `DefaultOperator.Or` & Singleton `ZVecFactory`
- **Root defects:**
  - `ZVecTextVectorIndex.cs:211` and `ZVecMediaVectorIndex.cs:353` hardcode `ZVecFtsDefaultOperator.And`, causing natural-language multi-word queries missing any single term to return 0 BM25 hits.
  - `ZVecTextVectorIndex.cs:298` and `ZVecMediaVectorIndex.cs:464` call global `factory.Shutdown()` inside individual collection `Dispose()`.
- **Required change:** Switch both FTS queries to `ZVecFtsDefaultOperator.Or`; lift `ZVecFactory` initialization/shutdown to a process-scoped singleton lifetime.
- **Done when:** Multi-word partial BM25 queries return ranked hits under `Or` in both text and media collections, and disposing one collection does not break sibling collections.

### 5. Task `3.3.1` (`partial`, re-opened) — Transactional SQLite Op-Log Outbox
- **Root defect:** Flat-file op-log writes outside the SQLite transaction can be permanently dropped on a mid-ingest crash.
- **Required change:** Persist `INSERT`, `DELETE`, `PIN`, and `UNPIN` op-log entries inside an atomic SQLite outbox table in `checkpoints.db` in the same commit as cursor/alias state.
- **Done when:** Crash-restart tests prove zero dropped op-log entries across mid-ingest kills.

### 6. Tasks `1.1.2` & `7.1.1` (`partial`, quick hygiene) — Dead Port & Broken Test Path
- **Required change:**
  1. Remove unused empty `ISecureStorage` port from v1 (`1.1.2`) until v1.5 sync/encryption needs it.
  2. Fix pre-existing `.cursor/skills/...` → `.agents/skills/...` path references in `tests/Recall.UnitTests/DocsSiteTests.cs` (L143, L264–265) so `Recall.UnitTests` passes cleanly.

---

## P2 — Do THIRD (Rebuild Core Product Features Once P0 + P1 Are Green)

### 7. Tasks `4.1.1–4.1.3`, `4.2.1`, `5.1.1`, `5.1.3`, `5.1.4`, `6.2.1`, `R.3` (`partial`, re-opened) — True Cross-Modal Multimodal Search
- **Required change (after `4.0.1`):**
  1. Store true transformer 768-d vectors across `items_image`, `items_video`, and `items_audio`.
  2. Fix `ZVecMediaVectorIndex.TrySetWordsCore` (`ZVecMediaVectorIndex.cs:215`) to locate and update rows in both long (`items_image`) and `_old` (`items_image_old`) collections.
  3. Enable unified cross-modal search in `TextSearchService` (`6.2.1`): embed text query once to 768-d, query 512-d (`items_text` + `_old` media) and 768-d (recent `items_image`, `items_video`, `items_audio`), and fuse dense + BM25 `OR` hits via RRF (`k=60`) inside per-modality groups (`GroupCap = 20`).
  4. Keep mobile audio (740M) gated desktop-only in v1.0 until real `android-arm64` RSS passes (`A.2.9`).
  5. Retire the `PictureExactFile.Promote` SHA-256 rank-1 hack (`PictureSearchService.cs:67–69`, `R.3`) once real visual/cross-modal retrieval passes organically.

### 8. Tasks `6.3.1` & `6.3.3` (+ `4.3.2`, `4.3.3`, `4.3.5`) (`partial`, `6.3.1` re-opened) — Lightweight, Fast, Retrieval-First OCR
- **Root defects:** Arabic mean CER = 63.9% (0/31 under 5%), 84 pages took 696.5 s (~8.3 s/page desktop CPU) due to 8.7 MP `MaxSide = 4000`, unconditional double-read per line (`OnnxOcrEngine.cs:446–455`), dead DirectML entry point, hardcoded `OcrModelFiles.cs` vs `appsettings.json`, and 2-minute `OcrIdleUnload` (`OnnxOcrEngine.cs:32`) overlapping audio loads.
- **Required change:**
  1. Keep OCR models **lightweight and fast** (retrieval-first, not publishing-grade WER).
  2. Diagnose & fix the 63.9% Arabic CER defect (audit preprocessing/CTC/RTL/model choice; canon freeze is lifted).
  3. Drop 8.7 MP `MaxSide = 4000` to a fast detector input size and stop wasteful unconditional double-reads on mono-script lines.
  4. Wire GPU/EP acceleration (Windows DirectML with adapter selection, Android NNAPI, Apple CoreML) with clean CPU fallback.
  5. Unify OCR model URLs/hashes cleanly in configuration and fix Spanish ground-truth table extraction in `tools/fetch-ocr-golden.ps1`.
  6. Enforce **explicit OCR session unload** whenever media/audio encoders load (`4.3.5`).
  7. Pass the retrieval-first gate (`6.3.3`): scanned Arabic & English keyword-search Recall@5 ≥ 85%, desktop CPU ≤ 1.5 s/page (faster with GPU EP) + real `android-arm64` timing, and sanity CER ceiling (≤ 25% mean per script).

### 9. Tasks `6.1.2` & `6.1.3` (`partial`, redesigned) — Working Production MRL Age-Tiering via Offline Gate
- **Root defects:** `src/Recall.Core/Age/AgeCutCorpus.cs:13` hardcodes `D:\A_S\Recall_DemoData\recall_demo_dataset` in production `Recall.Core` (making `FailClosedAgeCutDecision` always return `false` on user devices); dev test checked 4 self-query items at Recall@10 over 256 trailing zeros. `tools/mrl-eval/Program.cs` is an empty stub.
- **Required change:**
  1. Delete hardcoded `D:\A_S\Recall_DemoData` from `Recall.Core`.
  2. Build real offline `tools/mrl-eval` and `Recall.CorpusTests` evaluating 768d→512d and 768d→256d on `N ≥ 200+` real items (distinct queries ≠ stored items, real 768-d vectors after `4.0.1`).
  3. Certify pinned model SHA-256 hashes offline so production age-shortening (`6.1.2`) and pin/unpin (`6.1.3`) actually execute on user devices.

---

## P3 — Do FOURTH (Honest Benchmarks, Runtime Egress, Golden Corpus & Release Gates)

### 10. Tasks `2.2.5` & `A.2.9` (`partial`, re-opened) — Real Diverse-Vector Desktop & ARM Mobile Benchmarks
- **Required change:** Replace 1,000 identical `[1,0,0,...]` vectors (`TextIndexBenchmarks.cs:25–35`), stale ONNX load time, and `android-x64` emulator run with real diverse 10k/100k `llama.cpp` (`n_ubatch = 2048`) benchmarks on `win-x64` (`2.2.5`) and physical `android-arm64` hardware (`A.2.9`). Run scientific mobile quantization comparison (`U9`: `Q8_0` vs `Q5_K_M`/`Q4_K_M`), close `U1` (disk) and `U2` (RSS), and lock published Minimum & Recommended RAM values.

### 11. Tasks `7.1.2` & `7.1.3` (`partial` / `not-started`) — Runtime Zero-Egress & Real 7-Language Golden Retrieval
- **Required change:**
  1. `7.1.2`: Add automated OS-level network capture during end-to-end Windows ingest + search after model download proving **0 non-loopback packets/connections** (including WebView2 and native DLLs), plus Android airplane-mode verification, alongside `BannedSymbols.txt` and crash-restart with atomic SQLite op-log.
  2. `7.1.3`: Build `tools/corpus-builder` and `tests/Recall.CorpusTests` with `N ≥ 200–500` distractor docs and **paraphrased/cross-lingual queries** (retiring the 7-doc verbatim first-sentence test in `GoldenLanguageProofTests.cs`) across canonical v1.0 languages **AR, EN, FR, DE, ES, NL, PT** (Recall@10 ≥ 80%, cross-language spread ≤ 5 pts).

### 12. Tasks `7.2.4`, `7.2.1`, `P.1.1`, `P.3.2` (`not-started` / `partial`) — Buildability, Android 16 KB & Release Hygiene
- **Required change:**
  1. `7.2.4`: Rebuild in-house `ZVec.NET` (`D:\A_S\AdamSystems.ZVec.NET`) so `libzvec_c_api.so` has 16 KB page alignment (`≥ 16384`) — hard gate for Android v1.0 release (`P.2.2`, `P.2.5`).
  2. `7.2.1`: End-to-end verified `win-x64` + real `android-arm64` builds (zero bundled weights; Apple compile-verified in CI).
  3. `P.1.1`: Fill measured Minimum/Recommended RAM numbers and verified benchmark citations into `README.md`.
  4. `P.3.2`: Publish consumable `ZVec.NET` package feed (NuGet / GitHub Packages) so clean external clones build cleanly.
