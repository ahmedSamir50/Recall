Status: open (updated 10 Dec 2026 per ADR 0020).

## Open technical & scientific gates (do not invent values)

- **Cross-modal spike (`4.0.1`):** Prove true EmbeddingGemma 2 unified 768-d cross-modal alignment (text ↔ image, text ↔ video frame, text ↔ audio) through `mtmd_helper_eval_chunks` + Gemma 4 transformer + 512→768 projection in vendored `llama.cpp` `b11455` (`abeada3`). Multimodal phases (`4.1`, `4.2`, `5.1`, `6.2`) cannot close until this passes.
- **U1 (ship disk budget):** Open until measured on real `win-x64` and real `android-arm64` hardware after `n_ctx = n_ubatch = 2048` and offline MRL 512d/256d evaluation (`tools/mrl-eval`). Old InitDocs 80 MB / 150 MB figures stay retired.
- **U2 (ship RSS budget & Minimum/Recommended RAM):** Open until measured on real `win-x64` and real `android-arm64` hardware after `n_ctx = n_ubatch = 2048` and real OS memory probes (`ActivityManager.MemoryInfo`, `os_proc_available_memory()`). Both Minimum and Recommended RAM per device class must be derived from real measurements and clearly warned to users in Arabic and English.
- **U9 (mobile quantization quality — `Q8_0` vs `Q5_K_M` / `Q4_K_M`):** Unmeasured. Must be evaluated on real retrieval Recall@10 before locking mobile quant choices. Mobile audio stays desktop-only in v1 until real `android-arm64` RSS passes.
- **Native embedder tuning (`n_threads`, `n_ubatch`):** `n_ctx = n_batch = n_ubatch = 2048` is the Decision 2 target (superseding `7680`); exact desktop tiering (optional 4096/8192 on ≥16 GB) and thread tuning require a checked-in fixture and cosine baseline (`≥ 0.9999`) before shipping.
- **Recall@10 after chunk-boundary changes:** Unmeasured until the real `N ≥ 200–500` golden retrieval corpus (`7.1.3`) exists.
- **Physical Apple hardware verification:** `ios-arm64` and `maccatalyst-arm64` stay compile-verified on GitHub Actions (`apple-compile.yml`) per ADR 0015; they are not claimed as runtime-verified v1.0 ship targets until tested on physical Apple devices.
- **Linux desktop presence & shell:** `linux-x64` stays a v1 RID with no MAUI GUI shell; Linux tray, sign-in start, and search shortcut stay open on `features/desktop-presence.md`. `linux-arm64` and `win-arm64` are not v1 RIDs.
- **Desktop window hide behavior:** Whether hiding the desktop window keeps `ScopeWatchCoordinator` running (destroying calls `Stop` today).
- **v1.5 open measurements:** Face recognizer weights (Apache-compatible 256/512-d ONNX; 128-d stays forbidden), same-face cosine threshold, and Arabic extraction quality of `Qwen3-0.6B` via in-process `llama.cpp` GGUF.

## Closed on 10 Dec 2026 (ADR 0020)

- **U3 (crash telemetry):** Closed as strictly local-only crash logs in v1 (`7.2.2`). No remote crash reporter in v1.
- **Latency spec conflict on [performance](../performance.md):** Resolved into one canonical real-vector spec (replacing the 1,000-identical-vector and stale ONNX runs).
- **Golden retrieval languages:** Canonical v1.0 set is **AR, EN, FR, DE, ES, NL, PT** (ADR 0008); `canon.md` aligned. Chinese and Hindi stay v1.5.
- **OCR freeze:** Lifted in favor of lightweight, fast, retrieval-first ONNX OCR (`6.3.1`, `6.3.3`).
