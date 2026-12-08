# Windows WDDM Spill vs. VFlow Local — One-Page Study (`194` Audited ComfyUI Runs)

**Rescuing `16 / 16` Stock Video Hangs, Cutting Windows Shared-VRAM Spill up to `-13,809 MiB` (`7.55×`), and Reaching up to `2.74×` Speed Across `8–16 GB` GPUs**  
*Author: Chris H. · Released: 6 December 2026 · Engineered and validated with **AVC (Advanced Vision Coordinator)** · Patent Pending*

[![DOI: 10.5281/zenodo.24908951](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908951-blue)](https://doi.org/10.5281/zenodo.24908951)
![Paper & Figures: CC BY 4.0](https://img.shields.io/badge/paper%20%26%20figures-CC%20BY%204.0-blue)
[![Patreon: VFlow Local Public Beta](https://img.shields.io/badge/Patreon-VFlow%20Local%20Public%20Beta-FF424D?logo=patreon&logoColor=white)](https://www.patreon.com/DesignedByH/posts/vflow-local-for-177605440?utm_medium=clipboard_copy&utm_source=copyLink&utm_campaign=postshare_creator&utm_content=join_link)

> [!IMPORTANT]
> **Update — `VFlow Local` Public Beta Now Live on Patreon (Patreon Membership Required):** **`VFlow Local` for ComfyUI** is a premium local GPU optimization tool (now in **Public Beta**; **Patreon membership required** for download/access) designed to **save you from buying a new GPU** — rescuing `16 / 16` stock Windows video hangs across `8–16 GB` cards and delivering up to `2.74×` faster generation on your existing hardware: **[Get the VFlow Local Public Beta on Patreon](https://www.patreon.com/DesignedByH/posts/vflow-local-for-177605440?utm_medium=clipboard_copy&utm_source=copyLink&utm_campaign=postshare_creator&utm_content=join_link)**

[![VFlow Local for ComfyUI — Public Beta on Patreon](figures/vflow_local_hero_banner.png)](https://www.patreon.com/DesignedByH/posts/vflow-local-for-177605440?utm_medium=clipboard_copy&utm_source=copyLink&utm_campaign=postshare_creator&utm_content=join_link)

*Patreon membership required for VFlow Local Public Beta access. The 194-run study, tables, and figures below are completely free.*

---

![Windows WDDM Spill vs. VFlow Local — One-Page Study](figures/vflow_local_one_page_study.png)

*Full-resolution 300-DPI PDF: [VFlow_Local_One_Page_Study.pdf](VFlow_Local_One_Page_Study.pdf) · Full 10-table technical study: [README.md](README.md)*

---

## Plain-English Summary: Why Stock Windows Freezes vs. What `VFlow Local` Does

Whenever a multi-stage ComfyUI workflow (`17–38 GB` across text encoders, diffusion backbones, ControlNets/LoRAs, and `3D VAEs`) exceeds an `8–16 GB` GPU's VRAM on Windows 11, **Windows WDDM** silently spills overflow tensors across PCIe into system RAM (**Shared GPU Memory**).

- **Stock Windows (Reactive WDDM Spill):** Old encoder buffers and pinned host slabs remain resident when the heavy `3D VAE` decode or latent upscaler spikes. Windows pages **`9.8–15.5 GiB` (`10,081–15,917 MiB`)** over PCIe, freezing **`16 / 16` (`100%`)** Stock runs across all timeout-afflicted heavy video configurations — **even on an uncapped `16 GB` RTX 5080 over `PCIe 5.0`**.
- **`VFlow Local — Flow-P (Precision, Default)`:** Proactively clears finished stage buffers and releases stale host pins before heavy `KSampler` / `3D VAE` spikes — cutting uncapped `16 GB` *Hunyuan* spill by **`-12,519 MiB` (`4.68×`)**, rescuing **`16 / 16`** Stock hangs, and keeping **bit-exact output (`MSE = 0.0`, `SSIM = 1.000` across `44 / 44` untiled Plan A runs; `37.61 dB` VAE / `≥112.05 dB` audio on tiled *LTX-2.5*)**.
- **`VFlow Local — Flow-T (Turbo, Opt-In)`:** Stacks fixed virtual-address (`Static-VA`) CUDA Graph weight streaming (**`96%` `PCIe 3.0` bus overlap, `726 / 726` E2E checks, `0` breaks**), `FP8` Tensor Cores, and calibrated `SageAttention 2.2.0` on top of `Flow-P` — cutting uncapped `16 GB` *Hunyuan* spill by **`-13,809 MiB` (`7.55×`)**, reaching **`2.74×`** faster video and **`2.10×`** faster `1536²` images (`1.90×` on `8 GB`), retaining **`72.6%–95.8%`** of uncapped `16 GB` speed on `12 GB` caps (`79.7%` E2E / `90.1%` steady on `8 GB` *Flux*), and reverting cleanly to `Flow-P` with `0` residual hooks (`MSE = 0.0`).

---

## Side-by-Side: Gross Peak Windows WDDM Spill & Completion (`100% [MEAS]`)

| Workload & GPU Tier | Stock Windows Outcome & Peak Spill | `VFlow Local` `Flow-P` (`MSE = 0`) | `VFlow Local` `Flow-T` (Turbo) | Spill Cut vs. Stock |
| :--- | :---: | :---: | :---: | :---: |
| **HunyuanVideo 1.5 720p** *(Uncapped `16 GB`)* | **`HANG >510s`** (`15,917 MiB`) | **`394.7s`** (`3,398 MiB`) | **`144.0s*` / `210.3s` Std** (`2,107 MiB` Std) | **`-13,809 MiB` (`7.55×`↓)** |
| **LTX-2.5 22B AV** *(Uncapped `16 GB`)* | **`HANG >240s`** (`166.7 s/step`) | **`71.7s` PASS** | **`70.0s`** (`>3.4×` vs. hang) | **Native `16 GB` Hang Rescued** |
| **Wan 2.2 Dual-14B** *(Uncapped `16 GB`)* | `181.0s` (`13,256 MiB`) | **`179.5s`** (`8,713 MiB`) | **`97.8s*` / `123.7s` Std** (`8,933 MiB*`) | **`-4,543 MiB` (`Flow-P`)** |
| **HunyuanVideo 1.5 720p** *(`12 GB` Cap, `n=4`)* | **`0/4 HANG >510s`** (`11,215 MiB`) | **`427.2s` (`4/4` PASS)** (`7,256 MiB`) | **`162.8s*` / `236.5s` Std** (`6,534 MiB`) | **`-4,681 MiB` (`Flow-T`)** |
| **LTX-2.5 22B AV** *(`12 GB` Cap, `n=8`)* | **`0/8 HANG >300s`** (`10,081 MiB`) | **`123.6s` (`8/8` PASS)** (`8,726 MiB`) | **`96.5s`** (`73.3s` warm, `8,775 MiB`) | **`-1,356 MiB` (`Flow-P`)** |
| **LTX-2.5 22B AV** *(`8 GB / PCIe 3.0`)* | **`0/1 HANG >300s`** (`12,750 MiB`) | **`209.4s` PASS** (`11,936 MiB`) | **`151.9s`** (`11,920 MiB`) | **`-830 MiB` (`Flow-T`)** |
| **Flux.1-dev `1536²`** *(`8 GB` Cap, `v2.5.2`)* | `69.7s` | **`62.4s` (`1.12×`)** | **`36.74 ± 0.04s` (`1.90×`)** | **`79.7%` of `16 GB` Speed** |

*\*Model-aware adaptive video caching inside `Flow-T`; full-step Standard `Flow-T` is listed alongside. Emulated `8 GB / PCIe 3.0 / 1,200 MHz` runs isolate VRAM, PCIe bus (`12.80 GB/s`), and clock ceilings on `SM_120` (`960 GB/s` GDDR7 retained; physical `SM_89` `8 GB` hardware scaling is detailed in [README.md §7.4](README.md)).*

---

*Engineered and validated with **AVC (Advanced Vision Coordinator)** · Sister product: **`VFlow`** for DirectX 12 gaming · Study & figures licensed `CC BY 4.0` (Patent Pending) · Permanent Archive: [doi:10.5281/zenodo.24908951](https://doi.org/10.5281/zenodo.24908951).*
