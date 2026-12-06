# ComfyUI on 8–16 GB Windows GPUs: 16 / 16 Stock Video Hangs Rescued, Up to 2.74× Faster Generation While Keeping Precision, and Emulated 8 GB / PCIe 3.0 Outperforming Stock 12 GB / PCIe 5.0 Across 194 Audited Runs

**VFlow Local (`Flow-P` Precision & `Flow-T` Turbo) — Zero-Configuration Acceleration & Hang Rescue for Unmodified ComfyUI Workflows**  
*Author: Chris H. · Released: 6 December 2026 · Engineered and validated with **AVC (Advanced Vision Coordinator)** · Patent Pending*

[![DOI: 10.5281/zenodo.24908951](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908951-blue)](https://doi.org/10.5281/zenodo.24908951)
![Paper & Figures: CC BY 4.0](https://img.shields.io/badge/paper%20%26%20figures-CC%20BY%204.0-blue)

---

![VFlow Local One-Page Executive Study](figures/vflow_local_one_page_study.png)

*Full-resolution print PDF: [VFlow_Local_One_Page_Study.pdf](VFlow_Local_One_Page_Study.pdf) · Full 10-table technical study: [README.md](README.md)*

---

## Key Measured Outcomes (`194` Audited Runs Across `8 GB`, `12 GB`, Uncapped `16 GB` & Cloud `L4` — Zero Estimates)

- **`0 -> 16 / 16` Stock Heavy Video Hangs Rescued:** Even an uncapped `16 GB` RTX 5080 hung `100%` of the time on Stock Windows ComfyUI during *HunyuanVideo 1.5 720p* (`>510 s`) and *LTX-2.5 22B AV* (`>240 s`). **`Flow-P`** and **`Flow-T`** rescued all **`16 / 16`** timeout-afflicted video runs across `8 GB`, `12 GB`, and uncapped `16 GB` (`9 / 25` overall Stock video completion).
- **Up to `2.74×` Faster While Keeping Precision:**
  - **`Flow-P (Precision)` — Default:** Bit-exact lossless output (`MSE = 0.0`, `SSIM = 1.000` across `44 / 44` untiled Plan A runs; `37.61 dB` VAE / `≥112.05 dB` [`113.30 dB` med] audio on `8 / 8` tiled *LTX-2.5* runs) and up to **`1.24×`** faster *Flux.1-dev `1536²`* (`49.50` vs. `61.43 s` on `16 GB`; `62.36` vs. `69.72 s` on `8 GB`).
  - **`Flow-T (Turbo)` — Opt-In:** Stacks `Static-VA` CUDA Graphs (`96%` `PCIe 3.0` bus overlap, `726 / 726` E2E checks, `0` `Static-VA` breaks), `FP8` Tensor Cores (`1.89×–2.19×`), and `SageAttention 2.2.0` (`6.05×–6.86×` vs. Windows `SM_120` SDPA; `1.10×–1.17×` on `SM_89` L4)—reaching **`2.74×`** on *Hunyuan 1.5* (`143.96 s`*; `210.27 s` Std) and **`2.10×`** on *Flux `1536²`* (`29.28 s` on `16 GB`; **`36.74 ± 0.04 s` = `1.90×` on `8 GB`**), with automatic quality-gate fallback to `Flow-P` and `0`-hook `MSE = 0.0` revert.
- **`72.6%–95.8%` of Uncapped `16 GB` Speed Retained on `12 GB` & `8 GB` Caps:**
  - `12 GB` Cap (`Flow-T` vs. uncapped `16 GB`): *Qwen-Image 2.1* **`95.8%`** (`38.95` vs. `37.33 s`; `44.21 ± 0.20 s` `v2.5.2` cold-restart), *Wan 2.2 Dual-14B*\* **`91.1%`** (`107.29` vs. `97.78 s`; `80.6%` Std), *HunyuanVideo 1.5* **`88.9%`** (`236.5` vs. `210.3 s` Std), *Flux `1536²`* **`82.3%`** (`93.8%` warm), *LTX-2.5 22B AV* **`72.6%`** (`95.6%` warm).
  - `8 GB` Cap (*Flux `1536²`*, `v2.5.2`): Retains **`79.7%` E2E / `87.8%` all-step / `90.1%` steady-step** of uncapped `16 GB` speed.
- **Emulated `8 GB / PCIe 3.0 / 1,200 MHz` Beats Stock `12 GB / PCIe 5.0`:** On `SM_120` capped to `7.50 GiB`, `12.80 GB/s` `PCIe 3.0`, and `1,185–1,192 MHz` (`960 GB/s` GDDR7 retained; physical `SM_89` `8 GB` scales with SMs & GDDR6), `Flow-T` ran *Flux `1536²`* in **`69.62 ± 0.26 s`** (`< 73.36 s` `12 GB` Stock mean & `72.91 s` median, full `40/40` steps) and *Wan 2.2 `81f`* in **`198.25 s`**\* (`< 206.53 s` `12 GB` Stock mean; `188.30 s` warm median; `278.88 s` Std).

---

## Execution Flow (`Zero Config` + `0-Hook Revert`)

```mermaid
flowchart LR
    WF["Any ComfyUI Workflow (Zero Edits)"] --> AT["VFlow Auto-Tuner (Zero Config)"]
    AT -->|"Default"| FP["Flow-P (Precision): Bit-Exact MSE = 0 + 16/16 Hang Rescue"]
    AT -->|"Opt-In"| FT["Flow-T (Turbo): Up to 2.74x Faster + 96% PCIe 3.0 Overlap"]
    FT -.->|"Auto-Fallback / 0-Hook Revert (MSE = 0)"| FP
```

---

*Engineered and validated with **AVC (Advanced Vision Coordinator)** · Sister product: **`VFlow`** for DirectX 12 gaming · \*Model-aware adaptive video cache within `Flow-T` · Study & figures licensed `CC BY 4.0` (Patent Pending).*
