<p align="center">
  <img src="src/Recall.UI/wwwroot/brand/infinity-icon-small-dark.svg" alt="Recall" width="96" />
</p>

# Recall

**Find what's in your files by meaning. Entirely on your device, in Arabic and English.**

Recall is an on-device multimodal second brain built with .NET 10 MAUI Blazor Hybrid, in-process `llama.cpp` (EmbeddingGemma 2), and in-process `ZVec.NET`. You grant specific folders and file types. Recall indexes what you allowed, and Find runs in that same process. No account. No cloud copy of your files. No hosted vector database. No remote crash telemetry.

## Why Recall

- **Arabic and English, end to end.** Full Arabic right-to-left layout, Arabic text-layer PDF order restoration, and lightweight retrieval-first Arabic + English OCR.
- **No helper process.** Both the embedder (`llama.cpp` via `native/recall_embed.c`) and the vector database (`ZVec.NET`) run inside the app process — no daemon, no sidecar, no localhost server.
- **One network call, ever.** Downloading the public model weights (verified by SHA-256). The request carries no document name, no document text, no vector, and no device id. Zero runtime egress after download is enforced both statically (`BannedSymbols.txt`) and via automated OS-level runtime verification (`7.1.2`).
- **A plan you can audit.** [docs/plan.md](docs/plan.md) is the single public per-task board, including an Audit Re-Open Ledger tracking every gap found and re-opened (ADR 0020).
- **Designed for phones and everyday laptops.** The same codebase targets Windows and Android (`android-arm64`), with Apple shells compiled in CI, and a 2,048-token default context + Matryoshka truncation designed to fit real device memory budgets.

## What it can do today (in the tree)

- Grant folders and pick per-folder file types (Text, Code, Images, Video, Audio), with parent-wins overlap protection.
- Skip secrets, databases, lock files, `.gitignore` matches, cloud-only dehydrated files, generated dataset folders, and built-in skip folders (plus user-added skips).
- Download `embeddinggemma-2-Q8_0.gguf` with resume and SHA-256 verification, and index granted text, code, and text-layer PDFs with crash-safe SQLite checkpoints.
- Run hybrid dense + BM25 search over text and open hits locally.
- Switch the UI between Arabic (RTL) and English, name this device, and configure the 2/5/7-year age cutoff. Sync stays off.
- Watch granted folders while running (and foreground-diff on open/resume).

*Honest audit note (10 Dec 2026, [ADR 0020](docs/adr/0020-audit-reset-and-scientific-gates.md)):* Several previously closed tasks have been re-opened to fix core quality and scientific gaps before v1.0 release — specifically true cross-modal EmbeddingGemma 2 embeddings (`4.0.1`), 2,048-token mobile memory sizing & RAM warnings (`2.2.1`, `A.2.9`), BM25 `OR` & reconciliation integrity (`2.3.1`, `A.2.11`, `A.2.12`), lightweight fast Arabic/English OCR (`6.3.1`, `6.3.3`), offline MRL evaluation (`6.1.2`), real benchmarks (`2.2.5`, `A.2.9`), and runtime zero-egress + 7-language retrieval proofs (`7.1.2`, `7.1.3`).

## What v1.0 will do

- **True cross-modal search:** Find photos, sampled video moments, audio clips, and notes from a single natural-language query in Arabic, English, or European Latin languages (gated by spike `4.0.1`).
- **Lightweight, fast retrieval-first OCR & sibling transcripts:** Find scanned Arabic/English PDFs and printed text in images quickly without heavy transcription models, and attach existing sibling `.srt`/`.vtt`/etc. transcripts to media (no speech-to-text model).
- **Dynamic MRL age-shortening & pins:** Shrink older image, video, and audio vectors after 2, 5, or 7 years once validated offline per model hash, while pinned items stay at full width.
- **Explicit Minimum & Recommended RAM warnings:** Clear in-app Arabic and English guidance showing whether your device meets minimum or recommended RAM and what degrades below recommended.
- **Installable releases** for Windows (`win-x64`) and Android (`android-arm64`, gated on 16 KB page-aligned `libzvec_c_api.so`). Weights are downloaded on demand, never packed into installers.

## Hardware & memory requirements

Exact Minimum and Recommended RAM figures per device class are open measurement gates (`U2`, tasks `2.2.1` and `A.2.9`) pending the `n_ctx = n_ubatch = 2048` memory fix and real `win-x64` + `android-arm64` profiling. Once measured, both thresholds will be published here, in [docs/performance.md](docs/performance.md), and surfaced directly in the app in Arabic and English. Mobile audio (740M) stays desktop-only in v1.0 until real `android-arm64` RSS passes.

## Install and updates

No installer is published yet.
- First preview artifact: Windows zip (`Recall-v0.1.0-win-x64.zip`, task [P.2.1](docs/plan.md)).
- Android v1.0 APK (`Recall-vX.Y.Z-android-arm64.apk`, task [P.2.2](docs/plan.md)) gates on 16 KB page-aligned `libzvec_c_api.so` (`7.2.4`) and real `android-arm64` proofs (`A.2.9`, `7.2.1`).
- Mac and iOS runtime-verified installers wait for physical Apple hardware testing.

Updates are new downloads. Recall checks for nothing.

## Where it runs

- **v1.0 runtime-verified targets:** `win-x64` (`net10.0-windows10.0.19041.0`) and `android-arm64` (`net10.0-android` on real ARM hardware).
- **Compile-verified in CI (not yet physically runtime-verified):** `ios-arm64` (`net10.0-ios`) and `maccatalyst-arm64` (`net10.0-maccatalyst`) via `.github/workflows/apple-compile.yml`.
- **v1 RID with no GUI shell:** `linux-x64` (unit tests verified in WSL/Docker; .NET MAUI has no Linux target framework).
- **Not v1 RIDs:** `linux-arm64`, `win-arm64`, and `android-x64` (emulator diagnostic only).

## Roadmap

Recall's plan is public, per task, with honest re-opened statuses: [docs/plan.md](docs/plan.md) is the only progress table.

## Docs

Latest App Docs start at [docs/index.md](docs/index.md).

## Build

Release packaging runs on the developer machine; `.github/workflows/apple-compile.yml` is the single GitHub Actions workflow and compiles the Apple heads. See [CONTRIBUTING.md](CONTRIBUTING.md).

- **Embedder:** `LlamaTextEmbeddingEncoder` via `native/recall_embed.c` linked against vendored `llama.cpp` tag `b11455` (commit `abeada3`).
- **Vector DB:** In-house `ZVec.NET` `1.0.0-beta.6` (not yet published on `nuget.org`; builds currently restore from the local developer NuGet feed until published for external contributors under `P.3.2`).

## The future (v1.5)

v1 has no language model, no chat, and no generated summary. Planned opt-in v1.5 local notes (`Qwen3-0.6B`) will reuse the existing in-process `llama.cpp` GGUF runtime rather than adding a separate inference engine, and will stay off by default.

## License

The license is [LICENSE](LICENSE). It is source-available. Commercial use is not granted.
