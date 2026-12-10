Status: open for the ship gate (unified 10 Dec 2026 per ADR 0020). Previous 1,000-identical-vector and stale ONNX runs are invalidated as ship proofs.

## Canonical v1.0 Performance Specification

One canonical target table replaces the two previously conflicting tables (old task `2.2.5` vs. old `performance` skill):

| Metric | Desktop (`win-x64`, ≥8 GB RAM) | Mobile (real `android-arm64` hardware) | Scale & Validity Rules |
|---|---|---|---|
| **Single vector insert (`InsertOne`)** | ≤ 5 ms (mean) | ≤ 10 ms (mean) | Diverse unit vectors (not identical `[1,0,0,...]`), real ZVec HNSW (`M=16`, `efConstruction=200`, float32). |
| **Hybrid search top-20 (ZVec HNSW + BM25 `OR` + RRF `k=60`, `EfSearch=64`)** | ≤ 25 ms p95 at 10k; ≤ 50 ms p95 at 100k | ≤ 100 ms p95 at 10k; ≤ 200 ms p95 at 100k | Real diverse vectors + real text corpus; excludes query embed time (reported separately). |
| **Warm text query embed (in-process `llama.cpp`, short search query)** | ≤ 50 ms p95 | ≤ 250 ms p95 | Real `llama.cpp` (`b11455` / `abeada3`) with `n_ctx = n_ubatch = 2048`. |
| **Encoder cold load (`LoadTextEncoder`)** | ≤ 1,000 ms | ≤ 2,000 ms | Measured on **in-process `llama.cpp`**, NOT old ONNX Runtime. Not added into query latency. |
| **Retrieval-first OCR throughput (`6.3.3`)** | ≤ 1.5 s/page (CPU) or faster with GPU EP | Measured on real `android-arm64` | Lightweight mobile readers, sane detector input size (not 8.7 MP `MaxSide = 4000`), single-pass routing/merge without wasteful unconditional double-reads. |
| **Disk budget (`U1`) & RSS budget (`U2`)** | Open — derived from real `win-x64` measurement after `n_ubatch = 2048` | Open — derived from real `android-arm64` measurement after `n_ubatch = 2048` + mobile quant check (`U9`) | Every device class publishes measured **Minimum RAM** and **Recommended RAM**, enforced and warned in Arabic & English UI. |

> **Audit validity rule (ADR 0020):** Any benchmark run on identical vectors, an `android-x64` x86 emulator, or a superseded ONNX text runtime is **invalid** and cannot close `2.2.5` or `A.2.9`.

---

## Historical / Invalidated Measurements (Kept for Audit Trail Only)

### Invalidated Phase 2 / Addendum Benchmarks (Oct 2026 — Do Not Cite as Passing Gates)

- **Old desktop run (`2.2.5`, invalidated):** `InsertOne` mean 30.66 us, `HybridTop20` mean 2,202.43 us on **1,000 identical `[1,0,0,...]` vectors** (degenerate HNSW graph); `LoadTextEncoder` mean 727.3 ms measured on **deleted ONNX Runtime**, not `llama.cpp`; `EmbedOneSearchQueryAsync` unreported. Re-opened under `2.2.5`.
- **Old emulator run (`A.2.9`, invalidated):** `HybridTop20` mean 135.37 ms, `LoadTextEncoder` mean 886.14 ms on **`emulator-5554` (`android-x64` x86 desktop CPU, 1,000 identical vectors)** — not a real ARM phone and not a v1 RID. Re-opened under `A.2.9`.

### Pre-Reset Memory & `n_ubatch = 7680` Measurements (2 November 2026)

These measurements exposed why `n_ctx = n_batch = n_ubatch = 7680` broke phones and 8 GB laptops (leading to Decision 2 / ADR 0020 capping default/mobile context at `2048`):

| Measure (old `n_ubatch = 7680`) | Value |
|---|---|
| Weights on disk (`embeddinggemma-2-Q8_0.gguf`) | 295.5 MB |
| Framework base before model | 24.3 MB |
| Old `llama.cpp` compute buffers (`n_ubatch = 7680`) | 1,125.18 MiB device + 285.23 MiB host (~1.41 GiB) |
| Old declared floor (ADR 0016) | 1.81 GB (blocked 2 GB & 4 GB devices) |
| Single ~900-token embed peak working set | 1,370.6 MB (warm 35–46 ms on Vulkan) |
| 31-patch file (308,006 chars) peak working set | 2,708.8 MB (ratcheted 8 GB laptops into `Tight` / media-skipped!) |

*Planner & store hardening probes (2 Nov 2026, remain valid):*
- Boundary-free 5,007-char doc: 1 patch in 4 ms (fixed infinite loop).
- 1,328,889-char doc: 512 patches truncated in 27 ms.
- `recall_embed_token_ends` uncapped natively (`LlamaEmbedIntegrationTests.TokenEnds_RealLibrary_OneCall`): 204,838-byte doc → 39,285 ends in one call.

### Pre-Reset OCR Measurements (4 November 2026 — Baseline That Triggered Decision 3 / ADR 0020)

Baseline on Windows CPU (`Microsoft.ML.OnnxRuntime` 1.31, no DirectML entry point, `MaxSide = 4000` sending ~8.7 MP to a ~0.92 MP detector, running both English & Arabic readers on every line):

| Stage (single demo English page) | Value |
|---|---|
| Render (300 DPI) | 272 ms |
| Detector (`MaxSide = 4000`) | 1,472 ms |
| Reader (both readers per line) | 588 ms |
| Total infer | 2,105 ms |

External WinML ORT 1.24 DirectML probe on `[1,3,960,960]` proved GPU acceleration potential (adapter selection required — index 0 was Intel UHD):
- CPU: 161.4 ms mean
- DirectML adapter 0 (Intel UHD): 209.9 ms mean
- DirectML adapter 1 (NVIDIA RTX A4500): **18.1 ms mean** (~9× speedup)

Baseline 84-page Wikisource + phone corpus (`artifacts/ocr-golden/`, `manifest.csv`):
- **Wall-clock:** 84 pages in **696.5 s (~8.3 s/page)** — 2.3× over the 5-minute cap.
- **Accuracy (pre-reset):** Arabic 31 pages **63.9% mean CER (0 within 5%)**; English 32 pages 16.4%; French 8 pages 17.6%; German 7 pages 8.2%; Spanish 6 pages 137.8% (broken wikitext table extraction).
- **Action under ADR 0020:** `6.3.1` is re-opened alongside `6.3.3` and `4.3.2/4.3.3/4.3.5` to lift the model/resize freeze, fix the Arabic pipeline defect, drop `MaxSide = 4000` and double-reads, and gate on lightweight retrieval-first OCR performance.
