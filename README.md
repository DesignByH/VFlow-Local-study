# ComfyUI on 8–16 GB Windows GPUs: 16 / 16 Stock Video Hangs Rescued, Up to 2.74× Faster Generation While Keeping Precision, and Emulated 8 GB / PCIe 3.0 Outperforming Stock 12 GB / PCIe 5.0 Across 194 Audited Runs

**VFlow Local (`Flow-P` Precision & `Flow-T` Turbo) — Lossless `MSE = 0` VRAM Scheduling + Auto-Guarded Graph-Streamed Compute Eliminating Windows 11 WDDM Hang Cliffs Across 8–16 GB GPUs and Retaining 72.6%–95.8% of Uncapped 16 GB Speed**

**Author:** Chris H. · **Released:** 6 December 2026 · *Engineered and validated with **AVC (Advanced Vision Coordinator)** · Patent Pending*

[![DOI: 10.5281/zenodo.24908951](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908951-blue)](https://doi.org/10.5281/zenodo.24908951)
![Paper & Figures: CC BY 4.0](https://img.shields.io/badge/paper%20%26%20figures-CC%20BY%204.0-blue)
[![Patreon: VFlow Local Public Beta](https://img.shields.io/badge/Patreon-VFlow%20Local%20Public%20Beta-FF424D?logo=patreon&logoColor=white)](https://www.patreon.com/DesignedByH/posts/vflow-local-for-177605440?utm_medium=clipboard_copy&utm_source=copyLink&utm_campaign=postshare_creator&utm_content=join_link)

**Companion Executive Summary:** [One-Page Executive Study (`ONE_PAGE_STUDY.md`)](ONE_PAGE_STUDY.md) · [300-DPI Print Sheet (`VFlow_Local_One_Page_Study.pdf`)](VFlow_Local_One_Page_Study.pdf) · [Sister DirectX 12 Gaming Study (`VFlow`)](https://github.com/DesignByH/VFlow-study) · [Patreon Public Beta](https://www.patreon.com/DesignedByH/posts/vflow-local-for-177605440?utm_medium=clipboard_copy&utm_source=copyLink&utm_campaign=postshare_creator&utm_content=join_link)

> [!IMPORTANT]
> **Update — `VFlow Local` Public Beta Now Live on Patreon (Patreon Membership Required):** **`VFlow Local` for ComfyUI** is a premium local GPU optimization tool (now in **Public Beta**; **Patreon membership required** for download/access) designed to **save you from buying a new GPU** — rescuing `16 / 16` stock Windows video hangs across `8–16 GB` cards and delivering up to `2.74×` faster generation on your existing hardware: **[Get the VFlow Local Public Beta on Patreon](https://www.patreon.com/DesignedByH/posts/vflow-local-for-177605440?utm_medium=clipboard_copy&utm_source=copyLink&utm_campaign=postshare_creator&utm_content=join_link)**

[![VFlow Local for ComfyUI — Public Beta on Patreon](figures/vflow_local_hero_banner.png)](https://www.patreon.com/DesignedByH/posts/vflow-local-for-177605440?utm_medium=clipboard_copy&utm_source=copyLink&utm_campaign=postshare_creator&utm_content=join_link)

*Patreon membership required for VFlow Local Public Beta access. The 194-run study, tables, and figures below are completely free.*

---

## Plain-English Premise (60-Second Overview)

When a `17–38 GB` multi-stage diffusion pipeline (*Wan 2.2 Dual-14B*, *LTX-2.5 22B AV*, *HunyuanVideo 1.5*, *Qwen-Image 2.1 20B*, *Flux.1-dev*) runs on an `8–16 GB` Windows desktop GPU, two systems bottlenecks stall or throttle execution:

1. **Reactive Windows 11 WDDM Shared-VRAM Deadlocks (Even on Uncapped `16 GB`):** Transitioning from `7–12B` encoders to `8–22B` diffusion backbones and `1.8–2.5 GB` `3D VAE` / latent upscalers leaves dead stage allocations and pinned host slabs resident while new workspaces spike. Windows' kernel video memory manager (**WDDM**) reactively pages `9.84–15.54 GiB` (`10,081–15,917 MiB`) over PCIe—deadlocking **`16 / 16` (`100%`)** Stock runs across all timeout-afflicted heavy video configurations (`8 GB`, `12 GB`, and **even uncapped `16 GB`** on *LTX-2.5 22B AV* and *HunyuanVideo 1.5 720p*; `9 / 25` overall Stock video completion including `9 / 9` on *Wan 2.2* at `12–16 GB`).
2. **Dynamic Offload Pointer Churn & Host Standby-RAM Eviction:** Conventional layer-streaming hooks allocate new GPU pointers on every swap—invalidating **CUDA Graph** capture—while unquantized `16-bit` PCIe copies and `32 GB` Windows Standby-RAM disk faults stall Tensor Cores between steps.

**`VFlow Local`** resolves both bottlenecks for **unmodified ComfyUI graphs** (zero core file edits, zero checkpoint re-export) through **strictly two zero-configuration modes**:

- **`Flow-P (Precision)` — Default:** Proactively flushes dead stage buffers, releases stale encoder host pins, reclaims inactive CPU caches under tight RAM with sequential weight read-ahead, and spill-guards `3D VAE` decode with zero quantization or skipped steps. `Flow-P` rescues **`16 / 16`** Stock heavy video hangs across `8–16 GB`, delivers **bit-exact parity (`MSE = 0.0`, `SSIM = 1.000`) across all untiled pipelines** (`37.61 dB` VAE / `≥112.05 dB` audio [`113.30 dB` median] on spill-guarded tiled *LTX-2.5*), cuts uncapped `16 GB` WDDM spill by up to **`-12,518.7 MiB` (`4.68×`)**, and accelerates *Flux.1-dev `1536²`* by **`1.24×`** on `16 GB` and **`1.12×`** on `8 GB`.
- **`Flow-T (Turbo)` — Opt-In, Stacked on `Flow-P`:** Streams weights into fixed virtual-address (`Static-VA`) ping-pong buffers (**`726 / 726` E2E checks, `0` `Static-VA` intra-sampling breaks, overlapping `96%` of `PCIe 3.0` bandwidth**) while stacking **FP8 Tensor Cores**, **calibrated `SageAttention 2.2.0`**, and automatic model-aware temporal caching on supported video backbones. `Flow-T` retains **`72.6%–95.8%` of uncapped `16 GB` speed on `12 GB` caps** (**`79.7%` E2E / `90.1%` steady-step on `8 GB` *Flux***), reaches **`2.74×`** faster video (`143.96 s` w/ adaptive cache; **`-13,809.4 MiB` / `7.55×` spill cut** at `210.27 s` Standard) and **`2.10×`** faster `1536²` image generation (`29.275 s` on `16 GB`; **`36.74 ± 0.04 s` = `1.90×` on `8 GB`**), and enables an **emulated `8 GB / PCIe 3.0 / 1,200 MHz` `SM_120` config** to beat `12 GB / PCIe 5.0` Stock mean on *Flux* (`69.62` vs. `73.36 s`) and *Wan 2.2* (`198.25 s` w/ adaptive cache vs. `206.53 s` mean; `278.88 s` Standard), with `0`-hook `MSE = 0.0` revert.

---

## Abstract

Contemporary open-weights diffusion transformer (DiT) pipelines exceed `8–16 GB` consumer workstation VRAM by `1.5×–4.8×`, forcing Windows users into multi-minute WDDM paging hangs or manual offload scripts. Across **`194` audited end-to-end executions** and **`3` dedicated kernel/bus roofline suites (`100% [MEAS]`, `0` estimated slots)** spanning three hardware regimes—**Regime 1** (`NVIDIA GeForce RTX 5080` Blackwell `SM_120`, `PCIe Gen 5.0 x16`, evaluated at uncapped native `V16 = 16,303 MiB`, `V12 = 11.40 GiB` usable, and `V8 = 7.50 GiB` usable), **Regime 2** (`Cloud NVIDIA L4` Ada `SM_89`, `22.03 GiB` usable, `11.20 GiB/s` [`12.02 GB/s`] overlapped PCIe streaming), and **Regime 3** (`RTX 5080` `SM_120` constrained to `V8 = 7.50 GiB` usable + BIOS `PCIe Gen 3.0 x16` measured at `12.80 GB/s` [`11.92 GiB/s`] + locked `1,200 MHz` core, isolating `8 GB` VRAM, `PCIe 4.0 x8 / 3.0 x16` bus, and `~25.5 TFLOPS` compute ceilings)—we characterize both the lossless residency envelope and the stacked compute ceiling of **`VFlow Local`**.

In **Plan A (`104` randomized, counterbalanced paired runs)**, default **`Flow-P (Precision)`** achieved **`52 / 52` (`100.0%`) clean completions (`0` OOMs, `0` hangs, `52 / 52` Media Gates PASS: `44 / 44` untiled runs at bit-exact `MSE = 0.0 / SSIM = 1.000` plus `8 / 8` spill-guarded tiled *LTX-2.5* runs at `37.61 dB` VAE PSNR / `0.9764` SSIM and `≥112.05 dB` [`113.30 dB` median] stereo audio SNR)**, rescuing `12 GB` heavy video generation from `0 / 12` Stock completion to `12 / 12` PASS while cutting gross peak WDDM shared-VRAM spill by `-3,958.2 MiB` on *HunyuanVideo 1.5* and `-1,355.7 MiB` on *LTX-2.5 22B AV*, and reducing unpressured negative-control mean wall time by `-1.63%` (`-354.0 MiB` NVML peak). Extending evaluation to **uncapped native `16 GB` (`Pass 3`, `24` runs, zero artificial VRAM cap)** revealed that Stock Windows ComfyUI still deadlocks on **both** *LTX-2.5 22B AV* (`>240.18 s`) and *HunyuanVideo 1.5 720p* (`>510.23 s`, `15,916.8 MiB` [`15.54 GiB`] WDDM spill); `VFlow Local` rescued both (`16 / 16` timeout-afflicted heavy video runs rescued across `V16`, `V12`, and `V8`), cut *Hunyuan* `V16` WDDM spill to `3,398.1 MiB` (`Flow-P`, `-12,518.7 MiB`) and `2,107.4 MiB` (`Flow-T` Standard, **`-13,809.4 MiB` / `7.55×` reduction**; `3,206.0 MiB` / `-12,710.8 MiB` w/ adaptive cache), accelerated *Hunyuan* `V16` to **`210.27 s` (`1.88×` vs. `Flow-P`) / `143.96 s` (`2.74×` w/ adaptive cache)** and *Flux.1-dev `1536²` `V16`* to **`49.50 s` (`Flow-P`, `1.24×`) / `29.275 s` (`Flow-T`, `2.10×`)**, and directly measured **`72.6%–95.8%` end-to-end `V16` speed retention** across `12 GB` `Flow-T` workloads plus **`79.7%` E2E / `87.8%` all-step / `90.1%` steady-step retention on `8 GB` *Flux* (`36.74 ± 0.04 s` = `1.90×` vs. Stock in `v2.5.2`)**. Finally, in **Pass 2 (`16` runs at emulated `8 GB / PCIe 3.0 x16 / 1,200 MHz`)**, `Static-VA` CUDA Graphs overlapped **`96%` (`11.45 / 11.92 GiB/s`)** of physical `PCIe 3.0` bandwidth (`1.59×`, `MSE = 0.0`), enabling *Flux.1-dev* (`69.62 s` full-step vs. `73.36 s` mean / `72.91 s` median) and *Wan 2.2 Dual-14B* (`198.25 s` w/ adaptive cache vs. `206.53 s` mean / `188.30 s` median; `278.88 s` full-step Standard) to beat `12 GB / PCIe 5.0` Stock mean on `SM_120`.

> **Table 1 — At-a-Glance Validation Summary (`194` Audited End-to-End Runs + `3` Kernel/Bus Roofline Suites `[100% MEAS]`)**
>
> | Validation Campaign & Scope | Runs | Completion & Gross Spill vs. Stock | Throughput & Speedup `[MEAS]` | `V16` Speed Retention / Rigor & Fidelity Gates |
> | :--- | :---: | :--- | :--- | :--- |
> | **Plan A Confirmatory (`Flow-P`, `V12/V8/V16`)** | `104` | **`0/12 -> 12/12`** `V12` video rescue; up to **`-3,958 MiB`** spill cut | `-5.62%` *Wan 2.2*; `-1.63%` `CTRL-0` (`-354 MiB` NVML) | **`52/52`** Media PASS: **`44/44` untiled `MSE = 0`**; **`8/8` tiled `LTX` `37.61 dB` / `≥112.1 dB` (`113.3` med)** |
> | **Pass 3 Uncapped Native `16 GB` (`V16`, `PCIe 5.0`)** | `24`* | **`0/2 -> 2/2`** `V16` hangs rescued; **`-13,809 MiB` (`7.55×` Std)** spill cut | *Flux*: **`29.275 s` (`2.10×`)** (`Flow-P` `49.50 s`, `1.24×`); *Hunyuan*: **`143.96 s` (`2.74×` P)** | Establishes native `V16` baseline (`236/236` Static-VA checks, `0` breaks) |
> | **Pass 1 Constrained `12 GB / 8 GB` (`Flow-T`, `PCIe 5.0`)** | `34` | `6/6` strata clean; **`-4,681 MiB`** *Hunyuan* & **`-1,306 MiB`** *LTX* gross spill | *Flux `V12`*: **`35.56 s` (`2.06×` Stk; `31.21 s` warm = `2.45×` P / `2.35×` Stk)**; *Hunyuan*: **`162.80 s` (`2.57×` P)** | **`72.6%–95.8%`** of uncapped `16 GB V16` E2E speed (`V12`); `365/365` Static-VA (`0` breaks) |
> | **Pass 4 Warm-Cache Verification (`v2.5.2`, `V16/V12/V8`)** | `12` | **`100%`** of `V12` & `V8` cold-restart Standby-RAM spikes eliminated | *Flux `V8`*: **`36.74 ± 0.04 s` (`1.90×` Stk)**; *Qwen `V12`*: **`44.21 ± 0.20 s` T / `43.81 ± 0.80 s` P** (`4/4` clean) | **`79.7%` E2E / `87.8%` step (`90.1%` steady)** `V16` speed on `8 GB`! `31.69 GiB` RAM limit disclosed |
> | **Pass 2 Emulated `8 GB` (`PCIe 3.0 x16 / 1,200 MHz`)** | `16` | **`0/2 -> 2/2`** `V8` hangs rescued (**`16/16` timeout-strata total**; `9/25` overall Stk) | *Flux* **`69.62 s` (`1.71×`)** & *Wan* **`198.25 s` Cache* (`278.88 s` Std)** < `12G` Stock mean (`73.36 / 206.53 s`) | **`96%` `PCIe 3.0` overlap** (`11.45/11.92 GiB/s`, `1.59×`); `125/125` Static-VA (`0` VA brk; `2–6` stage GC) |
> | **Cloud Bandwidth-Constrained (`NVIDIA L4`, `11.20 GiB/s`)** | `4` | `0` Static-VA breaks, `+0.4 MiB` peak VRAM delta (`10,348 MiB` / `10.11 GiB`) | **`1.52×` E2E** (`9.523 -> 6.286 s`, `153.85 s` `torch.compile`), **`1.56×` denoise**, `1.35×` Static-VA | Live `SSIM = 0.7254` triggered **auto-fallback to `Flow-P`**; `0`-hook revert **`MSE = 0.0, SSIM = 1.000`** |

*\*Pass 3 comprises `20` Part A uncapped `V16` runs plus `4` Part B stock-clock `v2.5.1` confirmation runs (`IMG-2 @ V8` and `IMG-1 @ V12`). Combined E2E `Static-VA` pointer checks across Pass 1 (`365`), Pass 2 (`125`), and Pass 3 (`236`) = **`726 / 726` passed (`0` `Static-VA` intra-sampling breaks)**, plus `432 / 432` across the three `Static-VA` roofline suites.*

---

## 1. The 8–16 GB Windows AI Cliff & Related Systems Positioning

### 1.1 Three Structural Blind Spots in Stock Windows + ComfyUI Execution

Open-weights generative pipelines have evolved from compact single-stage UNets into multi-model graphs combining `7B–12B` vision-language encoders, `14B–22B` diffusion transformers, ControlNets, high-rank LoRAs, and `3D` causal video/audio VAEs totaling `17.25–38.03 GB` on disk. Under default auto-VRAM ComfyUI execution on Windows 11 (`8–16 GB` GPUs, `32 GB` system RAM), three compounding failure modes emerge:

1. **Stage-Boundary Workspace Collisions & Reactive WDDM Paging:** Standard PyTorch `cudaMalloc` allocations on Windows are governed by WDDM's `SysmemFallbackPolicy` below the ComfyUI graph layer, intervening only *after* local VRAM saturates. When a `2.52 GB` `3D VAE` or latent upscaler allocates multi-gigabyte workspaces while upstream encoder or diffusion slabs remain cached or host-pinned, WDDM demotes active GPU allocations into **Shared GPU Memory** across PCIe (`9.84–15.54 GiB` [`10,081.2–15,916.8 MiB`] gross spill across our timeout-afflicted video strata)—stalling `3D` convolutions in non-terminating paging loops even on an uncapped `16 GB` RTX 5080.
2. **Dynamic Offload Pointer Churn:** Eager per-layer streaming hooks materialize weights on the GPU before each module call and release them afterward. Allocating fresh virtual addresses on every layer swap invalidates **CUDA Graph** capture (`cudaErrorStreamCaptureInvalidated`), leaving execution bound by Python dispatch and un-overlapped PCIe copies.
3. **Host Standby-RAM Eviction on `32 GB` Desktops:** When model weights (`17–38 GB`) plus pinned staging buffers approach a `32 GB` host's usable RAM (`31.69 GiB`), Windows evicts clean model pages from Standby RAM. Subsequent stage transitions or cold runs fault weights back from SSD, dropping GPU clocks into idle host-wait states (`765–1,042 MHz`).

### 1.2 Related Systems Positioning

- **OS / Driver Fallback Virtualization (`Windows WDDM SysmemFallbackPolicy` & `CUDA Unified Memory`):** WDDM shared-memory fallback (`cudaMalloc` spill) and driver-managed `cudaMallocManaged` paging prevent immediate process aborts on minor over-allocations, but lack graph lookahead—paging active `3D VAE` tensors over PCIe and causing `16 / 16` timeouts across our `V16`, `V12`, and `V8` timeout-afflicted video strata (`9 / 25` overall Stock video completion, as *Wan 2.2* completed `9 / 9` at `V12 / V16`).
- **Dynamic Hook Offloading (`ComfyUI --lowvram` / Eager Block Streamers):** Bounds dedicated VRAM via per-module weight hooks, yet churns device pointers every step (preventing CUDA Graph capture), retains stale host pins across stage boundaries, and leaves unquantized `16-bit` (`BF16/FP16`) stages streaming full-width weights.
- **Static Pre-Quantized Checkpoints & Manual Step-Skip Nodes:** Pre-quantized `FP8`/`INT8`/`FP4` checkpoints (such as `flux1-dev-fp8` and `LTX-2.5 NVFP4` evaluated here) reduce static weight footprint effectively, yet require separate multi-gigabyte model downloads per precision format and cannot switch dynamically back to bit-exact `16-bit` reference precision within a single workflow; standalone step-caching nodes lack hardware-aware VRAM scheduling or automatic quality-gate fallback.

**`VFlow Local`** unites cooperative stage-aware residency (**`Flow-P`**) with `Static-VA` graph-safe streaming, `FP8` Tensor Core GEMMs, and calibrated `SageAttention 2.2.0` (**`Flow-T`**) across both unquantized `BF16` and pre-quantized checkpoints, with verified zero-hook same-process revert.

---

## 2. Architecture: Strict Two-Mode Design (`Flow-P` + `Flow-T`)

![VFlow Local Architecture: Cooperative Residency (Flow-P) + Stacked Graph-Streamed Compute (Flow-T)](figures/vflow_local_fig0_two_mode_architecture.png)

*Figure 0: Stock ComfyUI's reactive WDDM shared-VRAM thrash and dynamic pointer churn (left) versus `VFlow Local`'s cooperative two-mode architecture (right). `Flow-P (Precision)` is the lossless default; `Flow-T (Turbo)` stacks directly onto `Flow-P` with automatic fail-safe fallback and `0`-hook bit-exact revert.*

**Table 2 — `VFlow Local` Two-Mode Architectural Contract & Verified Guarantees**

| Architectural Dimension | **`Flow-P (Precision)` — Default** | **`Flow-T (Turbo)` — Opt-In, Stacked on `Flow-P (Precision)`** |
| :--- | :--- | :--- |
| **Core Objective** | Eliminate WDDM hangs/OOMs, shared-VRAM spill & Standby-RAM stalls with **zero model-weight change** | Stack `Static-VA` CUDA Graphs + `FP8` + quantized attention **onto `Flow-P`** to retain near-uncapped GPU speed |
| **Fidelity Contract** | **Bit-exact (`MSE = 0.0`, `SSIM = 1.000`)** across all untiled pipelines; spill-guarded tiled VAE on `LTX-2.5` (`37.61 dB` VAE, `≥112.05 dB` [`113.30 dB` med] audio) | `40.78 dB` *Qwen*, `31.5–31.9 dB` *Hunyuan*, `29.82 dB` *Flux*, `22.2–23.1 dB` chaotic `81f` *Wan*/*LTX* video + auto quality-gate fallback |
| **Residency & Host-RAM Engine** | Predictive stage-boundary workspace clearance, stale encoder host-pin release, tight-RAM inactive cache reclamation + sequential weight read-ahead, spill-guarded `3D VAE` | Inherits `Flow-P` residency + **`Static-VA` double-buffered CUDA Graph streaming (`726/726` E2E checks, `0` `Static-VA` intra-sampling breaks, `96%` `PCIe 3.0` overlap)** |
| **Compute Kernels** | Exact upstream PyTorch / cuBLAS kernels (`0` additional quantization, `0` skipped steps) | **FP8 Tensor Core GEMM** (halving streamed traffic on `16-bit` `BF16/FP16` stages; `1.89×–2.19×` `SM_120`) + **`SageAttention 2.2.0` (`smooth_k=True`, `6.05×–6.86×` vs. Win `SM_120` SDPA; `1.10×–1.17×` `SM_89` L4)** |
| **Workflow & Revert Safety** | Unmodified ComfyUI graphs (`0` core file edits); rescues **`16 / 16`** Stock timeout-strata video hangs (`8–16 GB`) | Same-process `Flow-T -> Flow-P` revert verified at **`0` residual hooks, `MSE = 0.0`, `SSIM = 1.000`** on both RTX 5080 & L4 |

> [!NOTE]
> **Strict Two-Mode Simplicity (`Flow-P` & `Flow-T` Only):**  
> Users never configure manual VRAM sliders, block counts, or third modes. Model-aware adaptive temporal caching on supported video backbones (*HunyuanVideo 1.5* and *Wan 2.2*) operates strictly inside `Flow-T (Turbo)` and is reported side-by-side with full-step Standard `Flow-T` across Tables 7, 8, 9, and 10.

---

## 3. Experimental Methodology, Hardware Regimes & Statistical Governance

### 3.1 Master Three-Regime Hardware & Software Specification (`100% [MEAS]`)

**Table 3 — Locked Hardware, PCIe Bus & Software Specification Across All Three Regimes (`194` E2E Runs)**

| Parameter | **Regime 1 — Primary Blackwell Workstation (`174` Runs `[MEAS]`)** | **Regime 2 — Cloud Bandwidth-Constrained (`4` Phases `[MEAS]`)** | **Regime 3 — Emulated Lower-End `8 GB` (`16` Runs `[MEAS]`)** |
| :--- | :--- | :--- | :--- |
| **Campaigns Executed** | Plan A (`104` runs) + Pass 1 (`34` runs) + Pass 3 Uncapped `V16` & Part B (`24` runs) + Pass 4 `v2.5.2` Warm-Cache (`12` runs) + Stock Roofline Suite | Live `SDXL 1.0` `1024²` `4`-phase E2E (`Flow-P`, `Sage+StaticVA`, `Flow-T Full` w/ `torch.compile`, `Flow-P Revert`) + L4 Roofline Suite | Pass 2 `V8` (`4/4` Workloads, `16` runs, `v2.5.1`) + `PCIe 3.0 / 1,200 MHz` Kernel/`Static-VA` Roofline Suite |
| **Host CPU & System RAM** | Intel Core i9-13900K (`24C / 32T`), `32 GB` DDR5-6000 (`31.69 GiB` usable) | Virtualized Cloud Xeon vCPU Host | Intel Core i9-13900K (`24C / 32T`), `32 GB` DDR5-6000 (`31.69 GiB` usable) |
| **Operating System** | Microsoft Windows 11 Pro (`Build 26200`, `10.0.26200`) | Linux (`x86_64`) | Microsoft Windows 11 Pro (`Build 26200`, `10.0.26200`) |
| **GPU & Architecture** | **NVIDIA GeForce RTX 5080** (Blackwell `SM_120`, `84 SMs`, `960 GB/s` `16,303 MiB` GDDR7) | **NVIDIA L4** (Ada Lovelace `SM_89`, `24 GB` GDDR6 / `22,563 MiB` = `22.03 GiB` usable) | **RTX 5080** (`SM_120`, `84 SMs`, `960 GB/s` GDDR7 retained) isolating `8 GB` VRAM, `PCIe 3.0` & `1,200 MHz` ceilings |
| **GPU Driver** | NVIDIA `621.01` | NVIDIA `580.82.07` | NVIDIA `621.01` |
| **PCIe Interface** | **`PCIe Gen 5.0 x16`** (`~53.0 GB/s` peak; `21.04 GiB/s` [`22.59 GB/s`] overlapped `Static-VA` measured) | Virtualized Cloud PCIe (NVML `Gen 1–3 x16`; **`11.20 GiB/s` [`12.02 GB/s`]** sustained overlapped `Static-VA` measured) | **BIOS `PCIe Gen 3.0 x16`** — measured **`12.80 GB/s` (`11.92 GiB/s`)** sustained pinned H2D (`83.86 ms` / `1,024 MiB`, matching `PCIe 4.0 x8`) |
| **Clocks & Thermal Gate** | Unlocked Stock Boost (`3,090 MHz` max, `15,001 MHz` GDDR7, `360 W` TDP; `2,602–2,925 MHz` pressured median, `964–1,005 MHz` `CTRL-0`; `0` thermal throttle events) | Stock Data-Center L4 (`72 W` TDP envelope) | **Locked `1,200 MHz` graphics clock** (`1,185–1,192 MHz` observed median across all `16` runs) |
| **Evaluated VRAM Tiers** | **`V16` (Pass 3):** Uncapped `16,303 MiB` (`14.54 GiB` pre-run free in Plan A)<br>**`V12`:** `11,673.6 MiB` target (`11.40 GiB` usable)<br>**`V8`:** `7,680.0 MiB` target (`7.50 GiB` usable) | `22.03 GiB` usable (`10,347.7–10,348.1 MiB` [`10.11 GiB`] peak during `SDXL` E2E) | **`V8`:** `7,680.0 MiB` target (`7.50 GiB` usable; `7,680.6–7,682.5 MiB` pre-run locked free) |
| **Software & Baseline CLI** | ComfyUI `dc9ffe6ad` (clean git tree; Stock = unmodified default auto-VRAM CLI), Python `3.14.0`, PyTorch `2.14.1+cu130`, CUDA `13.0`, `triton-windows 3.9.0`, `sageattention 2.2.0` (`smooth_k=True`) | Python `3.13.16`, PyTorch `2.14.1+cu130`, CUDA `13.0`, Triton `3.8.0`, `SageAttention v2` (`gcc` enabled for `torch.compile`) | ComfyUI `dc9ffe6ad` (clean git tree; Stock = default auto-VRAM CLI), Python `3.14.0`, PyTorch `2.14.1+cu130`, CUDA `13.0`, `triton-windows 3.9.0`, `sageattention 2.2.0` (`smooth_k=True`) |

### 3.2 Audited Workload Manifest & Statistical Protocol

**Table 4 — Audited Model Stacks, Disk Footprints, Clocks & Peak Temperatures (`Regime 1` `[100% MEAS]`)**

| Scenario & Tiers | Workflow & Complete Model Composition (`manifest.json`) | Total Disk Weights* | Output Geometry | Plan A Med Clock (`Stock` / `Flow-P`) | `Flow-T` Med Clock (`V12` / `V16`) | Plan A / All-Pass Peak Temp |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **`VID-3`** (`V16`, `V12`, `V8`) | **LTX-2.5 22B AV:** Gemma4-12B (`10.60 GB`) + LTX-2.5 22B `NVFP4` (`18.72 GB`) + 2× Upscaler (`1.00 GB`) + Video/Audio VAEs (`1.83 GB`) | `32.15 GB` (`29.94 GiB`) | `81f` (`1280×768`) + `48 kHz` Stereo FLAC | `2,921` / `1,766 MHz` | `2,734` / `2,872 MHz` | `76` / `76 °C` |
| **`VID-2`** (`V16`, `V12`) | **HunyuanVideo 1.5 720p:** Qwen2.5-VL-7B (`9.38 GB`) + ByT5 + SigLIP (`1.30 GB`) + Hunyuan 1.5 `BF16` DiT (`8.33 GB`) + FP16 3D VAE (`2.52 GB`) | `21.53 GB` (`20.05 GiB`) | `81f` (`1280×720`) | `2,842` / `2,801 MHz` | `2,704` / `2,790 MHz` | `76` / `83 °C` |
| **`VID-1`** (`V16`, `V12`, `V8`) | **Wan 2.2 Dual-14B I2V:** UMT5-XXL (`6.74 GB`) + High-Noise 14B (`14.29 GB`) + Low-Noise 14B (`14.29 GB`) + Dual LoRAs (`2.45 GB`) + VAE (`0.25 GB`) | `38.03 GB` (`35.42 GiB`) | `81f` (`832×480`) | `2,782` / `2,790 MHz` | `2,715` / `2,835 MHz` | `75` / `82 °C` |
| **`IMG-1`** (`V16`, `V12`, `V8`) | **Qwen-Image 2.1 20B + CNet + LoRA:** Qwen-Image (`20B`) + Qwen3.5-9B Encoder + 3.6 GB Fun-ControlNet Union + Rank-178 LoRA + VAE | `29.07 GB` (`27.07 GiB`) | `1024×1024` PNG | `2,246` / `982 MHz`† | `2,816` / `2,842 MHz` | `71` / `79 °C` |
| **`IMG-2`** (`V16`, `V12`, `V8`) | **Flux.1-dev High-Res Dual-Pass:** `flux1-dev-fp8` (`17.25 GB`, dual-pass `512×512` preview + untiled `1536×1536` high-res VAE spike) | `17.25 GB` (`16.06 GiB`) | `2 ×` (`512²` + `1536²`) PNGs | `2,606–2,640` / `2,602–2,625 MHz` | `2,745` (`2,842` V8) / `2,842 MHz` | `67` / `82 °C` |
| **`CTRL-0`** (`V16` Control) | **Unpressured Negative Control:** MOSS-Image Base INT8 (`5.41 GB`) + Qwen3.5-9B W4A8 (`7.34 GB`) + Flux2 VAE (`0.25 GB`) | `13.01 GB` (`12.11 GiB`) | `1024×1024` PNG | `964` / `1,005 MHz` | — *(Control)* | `68` / `68 °C` |

*\*Individual component weights are rounded to `0.01 GB` (`Wan 2.2` unrounded sum = `38.026 GB`, `CTRL-0` = `13.006 GB`); `82–83 °C` peak temperatures occurred during sustained `2,790–2,842 MHz` Pass 3 `V16` runs (`0` thermal throttle events across all `194` runs). †In Plan A `IMG-1 @ V12`, `6 / 8` Standby-RAM-evicted blocks idled at `765–1,425 MHz` (`982 MHz` 8-run median) while waiting on cold NVMe reads; `v2.5.2` sequential weight read-ahead restored full `2,850–2,857 MHz` boost clocks across `4 / 4` cold-restarted runs (Section 7.1).*

- **Statistical Governance (`Plan A` `104`-Run Confirmatory Design):** Each stratum executed `n = 8` randomized, counterbalanced `AB / BA` paired blocks (`n = 4` on `VID-2 @ V12` due to `510 s` Stock hang duration; `52` paired blocks = `104` total runs) with cold process isolation, pre/post VRAM-cap verification, `10 Hz` NVML + Windows PDH WDDM shared-memory telemetry, exact `2^n` paired sign-flip permutation `p`-values, **monotonic pooled `m = 6` Holm-Bonferroni** family-wise error control across all `6` pressured strata, and **zero excluded statistical outliers**.

---

## 4. Confirmatory `Flow-P (Precision)` & `8–16 GB` Video Hang-Rescue Results

![Even Uncapped 16 GB Hangs on Stock Windows: 16/16 Timeout-Strata Rescues & Spill Cuts](figures/vflow_local_fig1_video_hang_rescue_and_spill.png)

*Figure 1: Heavy video hang rescues and gross WDDM shared-VRAM spill reductions across uncapped native `16 GB` (`Pass 3 V16`), constrained `12 GB` (`Plan A V12`), and emulated `8 GB / PCIe 3.0` (`Pass 2 V8`), alongside the live `10 Hz` paired WDDM spill trace for `VID-2 @ V12` Block 0 (`0 / 16` Stock completion rescued to `16 / 16` PASS across timeout-afflicted strata).*

> [!IMPORTANT]
> **Empirical Finding — Even Uncapped `16 GB` Deadlocks on Stock Windows (`16 / 16` Timeout-Strata Hangs Rescued):**  
> Removing all VRAM caps in **Pass 3 (`V16`, full `16,303 MiB` GDDR7 on RTX 5080, `PCIe 5.0 x16`)** proved that Stock Windows ComfyUI still hangs `100%` of the time on **both** *LTX-2.5 22B AV* (`>240.18 s`, `166.7 s/step` thrash, `0` frames) and *HunyuanVideo 1.5 720p* (`>510.23 s`, **`15,916.8 MiB` [`15.54 GiB`] WDDM spill**, `0` frames). `Flow-P` completed both cleanly (`71.74 s` and `394.74 s`, cutting *Hunyuan* spill by **`-12,518.7 MiB` [`4.68×`]**), and `Flow-T` accelerated them to **`70.04 s`** and **`210.27 s` Standard (`-13,809.4 MiB` [`7.55×`] spill cut)** / **`143.96 s` w/ adaptive cache (`-12,710.8 MiB` [`4.96×`] spill cut)**. Across all `25` Stock heavy video runs (`VID-1`, `VID-2`, `VID-3`), *Wan 2.2* completed `9 / 9` at `V12 / V16`, while all `16` runs in `VID-2` (`V16/V12`), `VID-3` (`V16/V12/V8`), and `VID-1` (`V8`) hung (`0 / 16 -> 16 / 16` rescued by `VFlow Local`).

**Table 5 — Confirmatory `Plan A` Paired Results: `Flow-P (Precision)` vs. Stock ComfyUI (`104 / 104` Runs `[MEAS]`)**

| Stratum (`n` Paired Blocks) | Stock Clean Completion | `Flow-P` Clean Completion | Stock Wall Outcome | `Flow-P` Plan A Mean (`Median`) | Mean Peak NVML `A -> D` (`Δ MiB`) | Gross Peak WDDM Spill `A -> D` (`Δ MiB`) | Pooled `m=6` Holm `p` (`Raw Exact p`)§ & Fidelity Gate |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`VID-3 @ V12`** *LTX-2.5 22B AV* (`n=8`) | **`0 / 8` HANG** | **`8 / 8` (`100%`)** | **`>300.0 s` HANG** *(froze post-`80.98 s`)* | **`123.55 s`** (`107.69 s` med)* | `16,103.7 -> 15,993.0` (`-110.7 MiB`) | `10,081.2 -> 8,725.5` (**`-1,355.7 MiB`**) | `0.156250` (`0.03125`*) · Tiled `37.61 dB` VAE (`0.9764` SSIM), **`≥112.1 dB` (`113.3` med) Audio** |
| **`VID-2 @ V12`** *Hunyuan 1.5 720p* (`n=4`) | **`0 / 4` HANG** | **`4 / 4` (`100%`)** | **`>510.1 s` HANG** *(froze post-`386.43 s`)* | **`427.16 s`** (`425.84 s` med) | `16,080.9 -> 15,071.8` (**`-1,009.1 MiB`**) | `11,214.6 -> 7,256.4` (**`-3,958.2 MiB`**) | `0.304688` (`0.12500`*) · **`MSE = 0.0`, `SSIM = 1.000`** *(vs. clean single-stage ref)* |
| **`VID-1 @ V12`** *Wan 2.2 Dual-14B* (`n=8`) | `8 / 8` (`100%`) | **`8 / 8` (`100%`)** | `206.53 s` (`188.30 s` med) | **`194.92 s`** (`188.87 s` med; **`-5.62%`**) | `15,049.2 -> 14,385.5` (**`-663.7 MiB`**) | `13,256.8 -> 13,145.1` (`-111.7 MiB`) | `0.468750` (`0.46875`) · **`MSE = 0.0`, `SSIM = 1.000`** |
| **`CTRL-0 @ V16`** *MOSS+Qwen Control* (`n=8`) | `8 / 8` (`100%`) | **`8 / 8` (`100%`)** | `107.68 s` (`105.64 s` med) | **`105.92 s`** (`104.59 s` med; **`-1.63%`**) | `7,717.9 -> 7,363.9` (**`-354.0 MiB`**) | `276.0 -> 276.0` (`0.0 MiB`) | Control (`p = 0.625`‡) · **`MSE = 0.0`, `SSIM = 1.000`** |
| **`IMG-2 @ V8`** *Flux.1-dev `1536²`* (`n=8`) | `8 / 8` (`100%`) | **`8 / 8` (`100%`)** | `69.72 s` (`68.28 s` med) | **`72.99 s`** (`70.70 s` med; **`62.36 s` `v2.5.2`!**) | `15,981.2 -> 15,999.2` (`+18.0 MiB`) | `7,237.8 -> 7,145.5` (**`-92.3 MiB`**) | `0.304688` (`0.10156`) · **`MSE = 0.0`, `SSIM = 1.000`** |
| **`IMG-2 @ V12`** *Flux.1-dev `1536²`* (`n=8`) | `8 / 8` (`100%`) | **`8 / 8` (`100%`)** | `73.36 s` (`72.91 s` med) | **`85.11 s`** (`74.00 s` med; **`66.65 s` Pass 1**) | `15,895.9 -> 15,940.3` (`+44.4 MiB`) | `3,186.9 -> 3,213.9` (`+27.0 MiB`) | `0.250000` (`0.06250`) · **`MSE = 0.0`, `SSIM = 1.000`** |
| **`IMG-1 @ V12`** *Qwen-Image 20B* (`n=8`) | `8 / 8` (`100%`) | **`8 / 8` (`100%`)** | `43.72 s` (`37.95 s` med) | `90.69 s` (`100.00 s` med; **`43.81 ± 0.80 s` `v2.5.2`†**) | `15,879.2 -> 15,812.2` (`-67.0 MiB`) | `9,453.4 -> 9,917.7` (`+464.3 MiB`) | `0.140625` (`0.02344`) · **`MSE = 0.0`, `SSIM = 1.000`** |

*\*Pre-hang step contrasts compare complete `Flow-P` renders against truncated Stock runs that hung inside `3D VAE` / upscaler paging (`1` Stock `VID-3` run leaked `-167.0 MiB` post-run usable VRAM, vs. `0` leaks across all `52` `Flow-P` runs; where Stock hung with `0` frames on `VID-2`/`VID-3`, `Flow-P` fidelity was audited against a clean unpressured reference). §Table 5 reports monotonic `m = 6` pooled Holm-Bonferroni adjusted `p`-values across all `6` pressured strata (per-tier `m = 5` `V12` / singleton `m = 1` `V8` adjustment yields `0.117188, 0.125000, 0.187500, 0.101562, 0.250000, 0.468750`, all `NS`). ‡See Section 7.3 (`CTRL-0` TOST). †See Section 7.1 (`Plan A -> v2.5.2` Standby-RAM resolution).*

![Bit-Exact Lossless Fidelity Proof: 1536x1536 Flux.1-dev Under 8 GB VRAM Cap (400% NEAREST)](figures/vflow_local_fig3_visual_parity_proof.png)

*Figure 3: True `400% NEAREST` pixel-exact inspection of `IMG-2 @ V8` (*Flux.1-dev* `1536×1536` under an `8 GB` / `7.50 GiB` usable VRAM cap): full-frame `MSE = 0.000000`, `Max Abs Diff = 0`, `SSIM = 1.000000` (`44 / 44` untiled Plan A `Flow-P` runs; `8 / 8` spill-guarded tiled `LTX-2.5` runs scored `37.61 dB` VAE PSNR and `≥112.05 dB` [`113.30 dB` median; `112.05–115.06 dB` + `1/8` bit-exact `∞`] stereo `48 kHz` audio SNR).*

---

## 5. `Flow-T (Turbo)` Acceleration Across All Regimes & Native `16 GB` (`V16`)

![Flow-T (Turbo) Acceleration Across All 3 Regimes & V16/V12/V8 Tiers](figures/vflow_local_fig2_flow_t_speedup_and_8gb_recovery.png)

*Figure 2: Hardware-measured `Flow-T (Turbo)` performance across all three regimes — descending kernel/E2E rooflines (Panel A), paired `Flow-P`-normalized RTX 5080 `V16 / V12 / V8` wall times showing Standard `Flow-T` and Adaptive Cache overlays (Panel B), and emulated `8 GB / PCIe 3.0 x16 / 1,200 MHz` recovery with hatched hang-floor indicators (Panel C).*

### 5.1 Kernel & `Static-VA` CUDA Graph Rooflines Across All Three Regimes (`100% [MEAS]`)

**Table 6 — Measured Kernel & `Static-VA` Graph Rooflines (`RTX 5080 Stock`, `RTX 5080 1,200 MHz PCIe 3.0`, & `Cloud NVIDIA L4`)**

| Kernel / Subsystem Benchmark | Workload Shape | **RTX 5080 Stock (`PCIe 5.0 x16`) `[MEAS]`** | **RTX 5080 `1,200 MHz` (`PCIe 3.0 x16`, `12.80 GB/s`) `[MEAS]`** | **Cloud NVIDIA L4 (`SM_89`, `11.20 GiB/s`)§ `[MEAS]`** | Audited Accuracy & Pointer Integrity `[MEAS]` |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **`SageAttention 2.2.0` (`smooth_k=True`)**§ | *Flux* `1536²` (`9,216` tokens) | **`6.05×`** (`24.51 -> 4.06 ms`) | **`6.72×`** (`61.88 -> 9.21 ms`) | **`1.10×`** (`16.88 -> 15.33 ms`) | `45.70 dB` (`SM_120`) / `55.45 dB` (`L4`), `>=0.9992` cos |
| **`SageAttention 2.2.0` (`smooth_k=True`)**§ | *Wan 2.2* `720p` (`18,000` tokens) | **`6.48×`** (`64.28 -> 9.92 ms`) | **`6.59×`** (`153.36 -> 23.28 ms`) | **`1.14×`** (`43.19 -> 37.97 ms`) | `47.28 dB` (`SM_120`) / `53.90 dB` (`L4`), `>=0.9992` cos |
| **`SageAttention 2.2.0` (`smooth_k=True`)**§ | *Hunyuan 1.5* (`32,768` tokens) | **`6.46×`** (`203.16 -> 31.47 ms`) | **`6.86×`** (`504.61 -> 73.58 ms`) | **`1.17×`** (`140.75 -> 120.24 ms`) | `43.87 dB` (`SM_120`) / `54.01 dB` (`L4`), `>=0.9992` cos |
| **FP8 Tensor Core GEMM (`_scaled_mm`)**‖ | *Flux* MLP Up (`9216 × 3072 × 12288`) | **`2.19×`** (`7.08 -> 3.24 ms`) | **`2.11×`** (`15.61 -> 7.39 ms`) | **`1.75×`** (`11.42 -> 6.51 ms`) | `44.17 dB` (`SM_120`) / `43.76 dB` (`L4`), `0.9993` cos |
| **FP8 Tensor Core GEMM (`_scaled_mm`)**‖ | *Wan 2.2 14B* FFN (`18000 × 5120 × 13824`) | **`1.89×`** (`24.13 -> 12.74 ms`) | **`2.05×`** (`58.73 -> 28.66 ms`) | **`1.62×`** (`41.78 -> 25.81 ms`) | `44.31 dB` (`SM_120`) / `43.66 dB` (`L4`), `0.9993` cos |
| **`Static-VA` Ping-Pong CUDA Graph** | `16` offloaded layers (`1,024 MiB` swapped) | **`1.61×`** (`76.41 -> 47.52 ms`, **`21.04 GiB/s`** [`22.59 GB/s`]) | **`1.59×`** (`138.85 -> 87.31 ms`, **`11.45 GiB/s` = `96%` `PCIe 3.0` ceiling**) | **`1.35×`** (`120.28 -> 89.31 ms`, **`11.20 GiB/s`** [`12.02 GB/s`]) | **`0` graph breaks · `144/144` VA checks/suite · `MSE = 0.0` bit-exact** |

*§Windows `SM_120` SDPA Note: On PyTorch `2.14.1+cu130` for Windows, upstream `F.scaled_dot_product_attention` on Blackwell `SM_120` falls back to a slower kernel path (`24.51 / 64.28 / 203.16 ms` at `360 W`) than Linux `SM_89` FlashAttention-2 on a `72 W` Cloud L4 (`16.88 / 43.19 / 140.75 ms`). Consequently, `SageAttention 2.2.0` (`smooth_k=True`, stabilizing real-model outlier channels beyond isotropic synthetic benchmarks) eliminates that Windows `SM_120` SDPA penalty for **`6.05×–6.86×`**, whereas on Linux `SM_89` (`SageAttention v2` without `smooth_k`) the gain over fused FlashAttention-2 is **`1.10×–1.17×`**. ‖`torch._scaled_mm` timings measure end-to-end dynamic `BF16 -> FP8 E4M3` tensor scaling + Tensor Core GEMM vs. `BF16` GEMM.*

### 5.2 Uncapped Native `16 GB` (`V16`) Matrix on RTX 5080 (`Pass 3 Part A`, `20` Runs `[MEAS]`)

**Table 7 — Uncapped Native `16 GB` (`V16`, Zero Artificial VRAM Cap) Performance & Gross WDDM Spill Matrix (`Pass 3`, `[100% MEAS]`)**

| Stratum & Workload (`V16` Native) | Stock E2E (`Gross Spill`) `[MEAS]` | `Flow-P v2.5.1` E2E (`Gross Spill`) `[MEAS]` | **`Flow-T v2.5.1` Std E2E (`Gross Spill`) `[MEAS]`** | **`Flow-T` Adaptive Cache E2E (`Spill`) `[MEAS]`** | Verified Speedup & Fidelity (`0` VA Breaks) `[MEAS]` |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`IMG-2 @ V16`** *Flux.1-dev `1536²`* (`n=2`)‡ | `61.43 s` (`310.0 MiB`; `16,102.2 MiB` NVML) | **`49.50 s` (`1.24×`, `MSE = 0`)** (`276.0 MiB`; **`-1,607.1 MiB` NVML**) | **`29.275 s`** (`30.16 / 28.39 s`, `276.0 MiB`) | — *(Image)* | **`2.10×` vs. Stock** (`1.69×` vs. `Flow-P`) · `616.2 ms` (`598.2 ms` steady) · `29.82 dB / 0.9293` |
| **`VID-2 @ V16`** *HunyuanVideo 1.5 720p* (`81f`) | **`0 / 1` HANG (`>510.23 s`)** (**`15,916.8 MiB` spill!**) | **`394.74 s` PASS** (`3,398.1 MiB` = **`-12,518.7 MiB` spill**) | **`210.27 s`** (`2,107.4 MiB` = **`-13,809.4 MiB` / `7.55×`↓**) | **`143.96 s`** (`3,206.0 MiB` = **`-12,710.8 MiB`**) | **Rescue + `1.88×` Std / `2.74×` Cache vs. `Flow-P`** (`>3.54×` vs. hang)* · `31.51–31.86 dB / 0.930–0.935` |
| **`VID-3 @ V16`** *LTX-2.5 22B AV* (`81f + Audio`) | **`0 / 1` HANG (`>240.18 s`)** (`3,384.7 MiB` pre-hang; `166.7 s/step`) | **`71.74 s` PASS** (`5,666.4 MiB` spill) | **`70.04 s`** (`5,639.4 MiB` spill) | — | **Native `16 GB` Hang Rescued (`>3.43×` vs. hang)*** · `2,700.2 ms` (`1,042.5 ms` steady) · `23.07 dB / 0.7231` |
| **`VID-1 @ V16`** *Wan 2.2 Dual-14B* (`81f`) | `180.99 s` (`13,256.3 MiB` spill) | **`179.46 s` (`MSE = 0`)** (`8,713.2 MiB` = **`-4,543.1 MiB` spill**) | **`123.71 s`** (`9,720.1 MiB` spill) | **`97.78 s`** (`8,933.3 MiB` = **`-4,323.0 MiB`**) | **`1.46×` Std / `1.85×` Cache vs. Stock** · `8,523.1 ms` Std / `6,396.6 ms` Cache · `22.49 / 22.28 dB` |
| **`IMG-1 @ V16`** *Qwen-Image 2.1 `29 GB`*† | `38.26 s` (`6,634.2 MiB` spill) | `72.54 s` Pass 3 (`61.73 s` `v2.5.2` mean†, `MSE = 0`) | **`37.33 s` Pass 3** (`67.03 s` `v2.5.2` mean†; `6,634.2 MiB`) | — *(Image)* | **`1.02×` Pass 3 vs. Stock** · **`40.78 dB` PSNR / `0.9971` SSIM** · `2,842 MHz` |

*‡On `IMG-2 @ V16` (`n=2`), `summary` peak memory records the 2-run maximum (`[276.0, 310.0]` Stock spill, `[16,102.2, 16,101.7]` Stock NVML vs. `[14,492.4, 14,495.1]` `Flow-P` NVML; 2-run mean NVML delta = `-1,608.2 MiB`). \*On `VID-2 @ V16` and `VID-3 @ V16`, Stock hung with `0` output frames (`MSE` vs. Stock N/A). †On `IMG-1 @ V16`, `v2.5.2` cold-restarted pairs (`n=2`) averaged `61.73 s` (`[83.36, 40.11 s]`) on `Flow-P` and `67.03 s` (`[39.96, 94.10 s]`) on `Flow-T` due to the `31.69 GiB` physical host RAM ceiling on a `29.07 GB` stack (see Section 7.1).*

### 5.3 Constrained `12 GB` (`V12`) & `8 GB` (`V8`) Workstation Results (`Pass 1` + `v2.5.2` Warm-Cache `[MEAS]`)

**Table 8 — Constrained `V12` (`11.40 GiB`) & `V8` (`7.50 GiB`) End-to-End Results on RTX 5080 (`PCIe 5.0 x16`, `[100% MEAS]`)**

| Stratum & Model | Stock Baseline `[MEAS]` | `Flow-P (Precision)` `[MEAS]` | **`Flow-T (Turbo)` Standard `[MEAS]`** | **`Flow-T` Adaptive Cache `[MEAS]`** | Verified Speedup, Gross Spill & Fidelity `[MEAS]` |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`IMG-2 @ V12`** *Flux.1-dev `1536²`* | `73.36 s` (`72.91 s` med) | `66.65 s` Pass 1 (`85.11 s` Plan A) | **`35.56 s`** (`31.21 s` warm revert) | —§ | **`2.06×` vs. Stock** (`31.21 s` warm = **`2.45×` vs. `76.48 s` init `P` / `2.35×` vs. Stk**) · `29.82 dB / 0.9293` |
| **`IMG-2 @ V8`** *Flux.1-dev `1536²` (`8 GB`)* | `69.72 s` (`68.28 s` med) | **`62.36 ± 5.43 s` `v2.5.2`** (`72.99 s` A, `MSE = 0`) | **`36.74 ± 0.04 s` `v2.5.2`** (`40.12 s` `v2.5.1` / `71.00 s` P1) | — | **`1.90×` vs. Stock (`36.78 / 36.70 s` cold-restart!)** · `-103.5 MiB` P1 spill · `29.82 dB / 0.9293` |
| **`VID-2 @ V12`** *HunyuanVideo 1.5 720p* | **`0 / 4` HANG (`>510 s`)** | `418.96 s` Pass 1 (`427.16 s` Plan A) | **`236.46 s`** (`233.40 s` warm) | **`162.80 s`** | **Rescue + `1.77×` Std / `2.57×` Cache vs. Pass 1 `P`** · **`-4,681.0 MiB` gross spill** (`6,533.6 MiB`) · `31.51–31.86 dB` |
| **`VID-1 @ V12`** *Wan 2.2 Dual-14B `81f`* | `206.53 s` (`188.30 s` med) | `194.92 s` Plan A (`231.30 s` Pass 1) | **`153.51 s`** (**`133.03 s` warm**) | **`107.29 s`** | **`1.35×` mean (`1.55×` warm) / `1.92×` Cache vs. Stock** · `-126.3 MiB` gross spill · `22.17–22.28 dB / 0.768–0.772` |
| **`IMG-1 @ V12`** *Qwen-Image 2.1 `29 GB`* | `43.72 s` (`37.95 s` med) | **`43.81 ± 0.80 s` `v2.5.2`** (`41.65 s` `v2.5.1` / `90.69 s` A) | **`38.95 s` P1 mean** (`38.77 s` w) / **`44.21 ± 0.20 s` `v2.5.2`** (`92.51 s` P3) | —§ | **`1.12×` P1 vs. Stk mean (`0.97×` vs. `37.95 s` med); `0.99×` `v2.5.2` (`4/4` spikes gone!)** · **`40.78 dB / 0.9971`** |
| **`VID-3 @ V12`** *LTX-2.5 22B AV* | **`0 / 8` HANG (`>300 s`)** | `102.99 s` Pass 1 (`77.67 s` w; `123.55 s` Plan A) | **`96.45 s`** (**`73.25 s` warm `p1`**) | —§ | **Rescue + `1.07×` mean (`1.06×` w) vs. Pass 1 `P`** (`1.28× / 1.69×` vs. Plan A `P`) · **`-1,305.9 MiB` gross spill** · `23.07 dB / 0.7231` |

*§Why Adaptive Step Caching Is Automatically Disabled Outside Supported Video Backbones: Exploratory Pass 1 step-cache probes on `IMG-2 @ V12` (`25.14 s`, `19.05 dB / 0.6816` SSIM), `IMG-1 @ V12` (`36.50 s`, `34.69 dB / 0.9894`), and `VID-3 @ V12` (`69.67 s`, `18.84 dB / 0.4823` SSIM) degraded structural fidelity and are therefore disabled by default in `Flow-T`, restricting temporal step caching strictly to validated `HunyuanVideo 1.5` (`31.86 dB / 0.9350`) and `Wan 2.2` (`22.28 dB / 0.7723`).*

- **Same-Process Revert & Live Quality-Gate Auto-Fallback (`RTX 5080` & `Cloud NVIDIA L4` `[MEAS]`):**  
  1. **RTX 5080 (`IMG-2 @ V12`):** Within one persistent ComfyUI server, initial `Flow-P` ran in `76.48 s`, live-switching to `Flow-T` ran in **`31.21 s` (`2.45×` vs. initial `Flow-P` / `2.35×` vs. Stock)**, and reverting to `Flow-P` completed in `61.57 s` with **`0` residual hooks, `MSE = 0.0`, `Max Abs Diff = 0.0`, and `SSIM = 1.000`**.
  2. **Cloud NVIDIA L4 (`SDXL 1.0 1024²`, `4` Phases):** `Flow-P` ran in `9.523 s`, `Flow-T` (`torch.compile(reduce-overhead)` with Linux `gcc`, `153.85 s` one-time compile warmup) accelerated E2E execution to **`6.286 s` (`1.515×` = `1.52×` E2E / `1.560×` denoise, `+0.4 MiB` VRAM)**, and when `SDXL` FP8+attention quantization registered `17.29 dB` PSNR / `0.7254` SSIM (`< 0.995` strict gate), `VFlow Local`'s runtime telemetry **automatically flagged `2` quality-gate rejections and triggered fail-safe fallback to `Flow-P` (`precision`)**, with subsequent reverted `Flow-P` (`8.022 s`) restoring **`0` residual hooks, `MSE = 0.0`, and `SSIM = 1.000`**.

---

## 6. Directly Measured `%` `V16` Speed Retention & Emulated `8 GB / PCIe 3.0` Results

![Directly Measured % V16 Speed Retained (V12/V8 vs. Uncapped V16) & Emulated 8 GB Cross-Tier Wins](figures/vflow_local_fig5_silicon_recovery_and_cross_tier_knockouts.png)

*Figure 5: Panel A plots directly measured `%` `V16` Speed Retention (`(Flow-T V16 E2E / Flow-T Constrained E2E) × 100%`, where `100%` equals zero wall-time penalty from an `8 GB` or `12 GB` VRAM cap relative to an uncapped `16,303 MiB` RTX 5080). Panel B details Pass 2's cross-tier comparisons on `SM_120` constrained to `8 GB / PCIe 3.0 x16 / 1,200 MHz`.*

### 6.1 Directly Measured `%` Speed Retention (`Constrained V12 & V8` vs. `Uncapped Native V16`)

**Table 9 — Directly Measured `%` Speed Retention Relative to Uncapped `16 GB` (`V16`) Native `Flow-T` (`100% [MEAS]`)**

| Workload | `Flow-T` Variant | Uncapped `V16` E2E (`Denoise`) | Constrained Tier & Campaign | Constrained E2E (`Denoise`) | **E2E `V16` Retention `%`** | **Denoise Retention `%`** |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: |
| **`IMG-1` (*Qwen-Image 2.1 29 GB*)** | `Flow-T` | `37.33 s` (`2,176.1 ms`) | `V12 (12 GB)` — Pass 1 (`n=2`; `38.77 s` warm) | `38.95 s` (`2,404.1 ms`) | **`95.8%`** (`96.3%` warm) | **`90.5%`** (`90.52%`) |
| **`IMG-1` (*Qwen-Image 2.1 29 GB*)** | `Flow-T v2.5.2` | `37.33 s` (`894.7 ms` steady) | `V12 (12 GB)` — `v2.5.2` Cold-Restart (`n=2`) | `44.21 s` (`947.9 ms` steady) | **`84.4%`** *(Pass 3 single cold: `40.4%`)* | **`94.4%` steady‡** *(Pass 3 `v2.5.1`: `84.8%`)* |
| **`VID-1` (*Wan 2.2 Dual-14B 81f*)** | `Flow-T` Adaptive Cache | `97.78 s` (`6,396.6 ms`) | `V12 (12 GB)` — Pass 1 | `107.29 s` (`—`) | **`91.1%`** (`91.14%`) | — |
| **`VID-1` (*Wan 2.2 Dual-14B 81f*)** | `Flow-T` Standard | `123.71 s` (`8,523.1 ms`) | `V12 (12 GB)` — Pass 1 (`133.03 s` warm) | `153.51 s` (`11,073.1 ms`) | **`80.6%`** (**`93.0%` warm**) | **`77.0%`** (`76.97%`) |
| **`VID-2` (*HunyuanVideo 1.5 720p*)** | `Flow-T` Standard | `210.27 s` (`13,441.5 ms`) | `V12 (12 GB)` — Pass 1 *(Stock V16 & V12 HANG)* | `236.46 s` (`14,857.8 ms`) | **`88.9%`** (`88.92%`) | **`90.5%`** (`90.47%`) |
| **`VID-2` (*HunyuanVideo 1.5 720p*)** | `Flow-T` Adaptive Cache | `143.96 s` (`7,821.9 ms`) | `V12 (12 GB)` — Pass 1 *(Stock V16 & V12 HANG)* | `162.80 s` (`—`) | **`88.4%`** (`88.43%`) | — |
| **`IMG-2` (*Flux.1-dev `1536²`*)** | `Flow-T` | `29.275 s` (`616.2 ms`) | `V12 (12 GB)` — Pass 1 (`31.21 s` warm) | `35.564 s` (`714.9 ms`) | **`82.3%`** (**`93.8%` warm**) | **`86.2%`** (`86.20%`) |
| **`IMG-2` (*Flux.1-dev `1536²`*)** | **`Flow-T v2.5.2`** | `29.275 s` (`616.2` / `598.2 ms` stdy) | **`V8 (8 GB)` — `v2.5.2` Cold-Restart (`n=2`)** | **`36.739 s`** (`701.6` / `664.0 ms` stdy) | **`79.7%`** *(Pass 3 `v2.5.1`: `73.0%`)* | **`87.8%` (`90.1%` steady)** |
| **`VID-3` (*LTX-2.5 22B AV*)** | `Flow-T` | `70.04 s` (`2,700.2 ms`) | `V12 (12 GB)` — Pass 1 (`73.25 s` warm `p1`) | `96.45 s` (`4,497.2 ms`) | **`72.6%`** (**`95.6%` warm**) | **`60.0%`** (`60.04%`) |

*‡On `IMG-1 @ V12` in `v2.5.2`, sequential weight read-ahead reduced all-step mean denoise (`1,920.1 ms`) below Pass 3 `v2.5.1`'s `V16` all-step mean (`2,176.1 ms`, `113.3%`); comparing like-for-like steady steps (`>= 3`) against Pass 3 `V16` (`894.65 ms`) yields **`894.65 / 947.90 ms = 94.4%` (`94.38%`)** steady-step retention (`806.90 / 947.90 ms = 85.1%` against `v2.5.2` `V16`'s 2-run steady mean). Note that at `PCIe 5.0` `V8` (`8 GB`), `IMG-2` was directly paired against `V16`, whereas `VID-1/3` and `IMG-1` at `V8` were evaluated under the stricter `PCIe 3.0 / 1,200 MHz` Regime 3 below.*

### 6.2 Emulated Lower-End `8 GB / PCIe 3.0 x16 / 1,200 MHz` (`Pass 2`, `16` Runs `[MEAS]`)

**Table 10 — Pass 2 Emulated `8 GB` Results (`SM_120` @ `V8 = 7.50 GiB`, BIOS `PCIe Gen 3.0 x16` `12.80 GB/s`, Locked `1,200 MHz` — See Section 7.4 Caveat `[100% MEAS]`)**

| Pass 2 `8 GB / PCIe 3.0 / 1,200 MHz` Workload | Stock Baseline `[MEAS]` | `Flow-P v2.5.1` `[MEAS]` | **`Flow-T v2.5.1` `[MEAS]`** | **Verified Speedup & Cross-Tier Comparison `[MEAS]`** | Fidelity, Spill & `v2.5.1` Telemetry `[MEAS]` |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **`IMG-2 @ V8`** *Flux.1-dev `1536²`* (`n=2`) | `119.08 s` (`2/2`) | `120.56 s` (`2/2`, `0.99×`, `MSE = 0`) | **`69.62 s`** (`69.88 / 69.37 s`, **`±0.26 s`**) | **`1.71×` vs. Stock** (`1.73×` vs. `P`) · **Beats `12 GB / PCIe 5.0` Stock (`73.36 s` mean, `72.91 s` med, `71.86 s` min) full-step!** | `Flow-T`: `29.82 dB / 0.9293` · `Flow-P`: `5,012–5,328 MiB` pins freed · `80/80` Static-VA (`0` breaks) |
| **`IMG-1 @ V8`** *Qwen-Image 2.1 `29 GB`* (`n=1`) | `60.66 s` (`1/1`) | **`58.61 s`** (`1/1`, **`1.03×` Stk**, `MSE = 0`) | **`57.41 s`** (`1/1`) | **`1.06×` vs. Stock** (`1.02×` vs. `P`) · **Standby-RAM cliff solved on `PCIe 3.0`!** | `Flow-T`: **`40.78 dB / 0.9971` SSIM** · `12/12` Static-VA (`0` VA brk; `3–6` stage GC) |
| **`VID-3 @ V8`** *LTX-2.5 22B AV* (`81f + Audio`) | **`0 / 1` HANG (`>300.11 s`)** | **`209.35 s`** (`1/1` **Hang Rescued**, `-814.5 MiB` spill) | **`151.94 s`** (`1/1`) | **`1.38×` vs. `Flow-P`** (**`>1.98×` vs. `>300.11 s` hang**) · `81f` + `48 kHz` audio | `Flow-T`: **`-830.4 MiB` spill** (`11,919.7 MiB`), `23.07 dB / 0.7231` · `Flow-P`: `10,806.8 MiB` pins freed · `0` VA brk (`2` stage GC) |
| **`VID-1 @ V8`** *Wan 2.2 Dual-14B* (`81f`) | **`0 / 1` HANG (`>420.18 s`)** | **`398.06 s`** (`1/1` **Hang Rescued**, `MSE = 0` clean ref) | **`278.88 s` Std** / **`198.25 s` Cache*** (`n=1`) | **Std `1.43×` vs. `P`** · **Cache* `2.01×` vs. `P` (`>2.12×` vs. hang) < `12G` Stock mean (`206.53 s`; warm med `188.30 s`)!** | Cache* **`22.28 dB / 0.7723`** (Std `22.17 dB / 0.7679`) · `Flow-P`: `4,020` read-ahead prefetches · `0` VA / `0` GC breaks |

*\*Model-aware adaptive video cache within `Flow-T` (`9 / 12` computed steps, `22.28 dB` PSNR vs. `22.17 dB` full-step Standard `Flow-T`). See Section 7.4 for `SM_120` vs. physical `SM_89` `8 GB` hardware scaling.*

> [!TIP]
> **Cross-Tier Analysis on `SM_120` (`-34%` VRAM, `-76%` PCIe Bandwidth & `-56%` Clock Speed `[MEAS]`):**  
> Constrained to **`7.50 GiB` usable VRAM, `12.80 GB/s` `PCIe 3.0`, and `1,185 MHz`**, **`Flow-T`** beat full-clock (`2,606 MHz`), `12 GB`, `PCIe 5.0` Stock RTX 5080 **outright at full step count** on *Flux.1-dev `1536²`* (**`69.62 ± 0.26 s` vs. `73.36 s` mean / `72.91 s` median / `71.86 s` fastest block**). On `38.03 GB` *Wan 2.2 Dual-14B* (`n=1`), full-step Standard `Flow-T` rescued Stock's `>420.18 s` `V8` hang in `278.88 s`, while `Flow-T` w/ adaptive video caching (**`198.25 s`**) beat `12 GB / PCIe 5.0` Stock's `8`-block *mean* (`206.53 s`, `3/8` blocks `225.7–258.5 s`) while trailing its warm *median* (`188.30 s`).

---

## 7. Epistemic Transparency, Root-Cause Diagnostics & Honest Limitations

![Three-Regime PCIe Bandwidth Profile & Complete Standby-RAM Resolution (Plan A -> v2.5.2)](figures/vflow_local_fig4_system_regimes_and_pstate_diagnostic.png)

*Figure 4: Host-to-GPU PCIe streaming budgets across all three regimes (Panel A) and verbatim `8`-block Standby-RAM diagnostic of `IMG-1 @ V12` alongside the plotted `9`th bar group confirming `v2.5.2`'s cold-restart spike elimination (`43.81 s` `Flow-P` / `44.21 s` `Flow-T`, Panel B).*

1. **Standby-RAM Eviction on `32 GB` Hosts (`Plan A -> v2.5.2`) & Exact `31.69 GiB` Physical RAM Boundary (`IMG-1 @ V16`):**  
   - *Diagnosis (`Plan A`):* On `IMG-1 @ V12` (*Qwen-Image 2.1*, `29.07 GB` stack on `31.69 GiB` usable DDR5), `Flow-P` matched Stock when host RAM was warm (`b00 = 41.58 s`, `b06 = 41.82 s`), but averaged `90.69 s` (`100.00 s` median) vs. `43.72 s` Stock (`37.95 s` median, `Holm p = 0.140625`, `NS`) because alternating processes evicted Standby-RAM pages to SSD (`765–1,042 MHz` host-wait clocks). Single cold-SSD reloads likewise appeared in Pass 1 `IMG-2 @ V8` (`71.00 s` mean) and Pass 3 `v2.5.1` `IMG-1 @ V12` (`92.51 s` single cold run).
   - *Verified Resolution (`v2.5.2` Cold-Restarted Pairs, `12` Runs):* Combining stale encoder host-pin release (`5,068.3 MiB` `Flow-T` / `5,369.1 MiB` `Flow-P` freed on *Flux* `v2.5.2`; `5,012.4–5,327.5 MiB` in Pass 2) with tight-RAM inactive CPU encoder cache reclamation and sequential weight read-ahead **eliminated `100%` of cold-restart spikes on `V12` and `V8`**: across `n = 2` cold-restarted pairs per arm, `IMG-2 @ V8` dropped from `82.31 s` -> **`62.36 ± 5.43 s`** (`[67.79, 56.94 s]` `Flow-P`, beating `69.72 s` Stock!) and from `71.00 s` -> `40.12 s` (`v2.5.1`) -> **`36.74 ± 0.04 s`** (`[36.78, 36.70 s]` `Flow-T`, **`1.90×` faster than Stock**), while `IMG-1 @ V12` stabilized to **`43.81 ± 0.80 s`** (`[43.01, 44.61 s]` `Flow-P`) and **`44.21 ± 0.20 s`** (`[44.41, 44.00 s]` `Flow-T`, `-48.30 s` faster than Pass 3's cold outlier!).
   - *`32 GB` Host-RAM Boundary at Native `16 GB` (`IMG-1 @ V16`):* While Pass 3 `Flow-T` ran in **`37.33 s`** (`1.02×` vs. `38.26 s` Stock) and `1 / 2` `v2.5.2` cold-restarted runs hit **`40.11 s` (`Flow-P`) / `39.96 s` (`Flow-T`)**, the alternate cold-restarted run (`83.36 s` `Flow-P` / `94.10 s` [`94.095 s`] `Flow-T`) brushed the `31.69 GiB` physical RAM ceiling because a file-backed `9B` text encoder (`~0.06 GiB` [`51.7–68.0 MiB`] private heap) + `13.25 GiB` (`13,571 MiB`) diffusion read-ahead + `6.48 GiB` (`6,634 MiB`) WDDM shared pool + `~4.2 GiB` (`4.5 GB`) ControlNet/LoRA + `~6.0–6.5 GiB` OS working set totals `~30.0–30.5 GiB`, triggering a one-time `Step-1` disk fault (`53.3–64.6 s`) while steady-state denoising stayed `798.8–850.9 ms/step` across all four runs. Workstations running `>= 29 GB` multi-encoder stacks uncapped on `16 GB` VRAM across repeated cold restarts benefit from `48–64 GB` host RAM or bounded read-ahead sizing.
2. **Per-Architecture Fidelity vs. Speedup Envelope (`Flow-T`) & Runtime Compiler Independence:**  
   `Flow-T` preserved near-transparent visual parity on *Qwen-Image 2.1* (`40.78 dB / 0.9971` SSIM, where `Flow-T`'s head-dimension safety guard automatically kept `2 / 3` of attention calls on exact SDPA — `1,152` guarded vs. `576` `SageAttention` calls per `12`-step run), strong photographic parity on *Flux.1-dev `1536²`* (`29.82 dB / 0.9293` SSIM), and high temporal fidelity on `BF16` *HunyuanVideo 1.5 720p* (`31.51 dB / 0.9303` Std; `31.86 dB / 0.9350` adaptive cache at `2.57×–2.74×`). On *Wan 2.2 Dual-14B* (`22.17–22.49 dB` Std; `22.28 dB / 0.7723` adaptive cache) and *LTX-2.5 22B* (`23.07 dB / 0.7231`), low-precision scaling shifts chaotic `81`-frame trajectories (and because *LTX-2.5* already ships in `NVFP4`, `Flow-T` cannot further halve its weight traffic via `FP8`, explaining its modest `1.02×–1.07×` `V16/V12` gain vs. `1.88×` on `BF16` *Hunyuan*); users requiring bit-exact determinism revert to `Flow-P` (`0` hooks, `MSE = 0.0`) in one click. All Windows RTX 5080 campaigns executed without runtime MSVC JIT (`cl.exe` absent from `PATH`), using prebuilt wheel kernels (`sageattention 2.2.0` + `cuBLAS` FP8 + `Static-VA` residency + `Flow-P` scheduling).
3. **Unpressured Negative Control (`CTRL-0 @ V16` TOST Equivalence):**  
   When the `13.01 GB` stack fit inside `16 GB` VRAM (`7.54 -> 7.19 GiB` [`7,717.9 -> 7,363.9 MiB`] NVML peak, `-354.0 MiB`), `Flow-P` reduced mean wall time by **`-1.63%`** (`107.68 -> 105.92 s`; paired relative mean `-1.28%`, `90% CI [-6.60%, +4.03%]`). Against a strict `±1.0%` equivalence margin, TOST did not reach formal equivalence (`p_TOST = 0.539` parametric, `p_TOST_perm = 1.000`) due to run-to-run low-clock P-state variance across both Block 0 (`-16.40%`, Stock cold-start `123.92 s`) and Block 7 (`+11.46%`, `Flow-P` `117.32 s` @ `810 MHz` vs. Stock `105.26 s`).
4. **Emulated `SM_120` `8 GB / PCIe 3.0` vs. Physical Entry-Level `SM_89` `8 GB` Hardware (`Regime 3`):**  
   Regime 3 isolates the `7.50 GiB` usable VRAM ceiling, `12.80 GB/s` (`11.92 GiB/s`) `PCIe 3.0 x16` (= `PCIe 4.0 x8`) host bus bottleneck, and `1,185–1,192 MHz` (`~25.5 TFLOPS`) compute ceiling, while retaining the RTX 5080's Blackwell `SM_120` architecture (`84 SMs`, `64 MB` L2, `960 GB/s` local GDDR7, and `6.59×–6.86×` `SageAttention` gain over Windows `SM_120` SDPA). Under `7.50 GiB` inter-stage transitions in Pass 2, upstream ComfyUI stage-boundary allocator GC fired `2` times on `VID-3 @ V8` and `3–6` times on `IMG-1 @ V8` (`0` on `IMG-2 @ V8` and `VID-1 @ V8`), while intra-sampling `Static-VA` graph breaks remained **`0 / 0`** across all `16` runs. Physical entry-level `8 GB` Ada cards (`RTX 4060 / 4060 Ti 8 GB`, `SM_89`, `24–34 SMs`, `272–288 GB/s` GDDR6, where `SM_89` `SageAttention` yields `1.10×–1.17×` over fused FlashAttention-2 and `FP8` yields `1.62×–1.75×` per Table 6) will exhibit longer absolute compute times and lower pure attention multipliers while benefiting directly from `96%` `PCIe 3.0` weight-streaming overlap, `FP8` GEMMs, host-pin release, and `100%` WDDM hang rescue.

---

## 8. Reproducibility, Governance & Conclusion

- **Single-Source Programmatic Binding:** All metrics across Tables `1–10` and Figures `0–5` bind to a single audited measurement manifest (`0` estimated slots) and render deterministically on CPU (`IHDR/IDAT/IEND` clean `2400px` PNGs).
- **Attribution & Sister Architecture:** Engineered and validated with **AVC (Advanced Vision Coordinator)**. **`VFlow Local`** targets local AI workstation pipelines in ComfyUI; its sister architecture, **`VFlow`**, provides cooperative DirectX 12 sub-resource VRAM management for unmodified real-time games.

**Conclusion:** Even an uncapped `16 GB` flagship workstation GPU deadlocks under Windows 11 WDDM shared-memory paging on modern `21–32 GB` video diffusion pipelines (`0 / 16` Stock completion across timeout-afflicted `8–16 GB` strata). By uniting lossless stage-aware residency and host page-cache read-ahead (**`Flow-P`**) with `Static-VA` CUDA Graph weight streaming, `FP8` Tensor Cores, and calibrated `SageAttention 2.2.0` (**`Flow-T`**), **`VFlow Local`** restores `100%` (`16 / 16`) timeout-strata video completion, cuts gross WDDM shared-VRAM spill by up to `-13,809.4 MiB` (`7.55×`), retains **`72.6%–95.8%`** of uncapped `16 GB` speed across `12 GB` workloads (**`79.7%` E2E / `90.1%` steady-step on `8 GB` *Flux***), and enables an emulated `8 GB / PCIe 3.0 / 1,200 MHz` configuration to beat `12 GB / PCIe 5.0` Stock mean—without workflow edits or sacrificing `0`-hook bit-exact reversibility.

---

## 9. Citation & License

All manuscript text, tables, and figures in this repository are licensed under **[Creative Commons Attribution 4.0 International (`CC BY 4.0`)](LICENSE)**. The `VFlow Local` runtime software is proprietary and excluded; patent and trademark rights are expressly reserved under Section 2(b)(2) of `CC BY 4.0` (*U.S. Provisional Patent Applications Pending*).

```bibtex
@techreport{h2026vflowlocal,
  author      = {H., Chris},
  title       = {{ComfyUI on 8-16 GB Windows GPUs: 16 / 16 Stock Video Hangs Rescued, Up to 2.74x Faster Generation While Keeping Precision, and Emulated 8 GB / PCIe 3.0 Outperforming Stock 12 GB / PCIe 5.0 Across 194 Audited Runs}},
  institution = {VFlow Systems Research},
  year        = {2026},
  month       = dec,
  doi         = {10.5281/zenodo.24908951},
  url         = {https://github.com/DesignByH/VFlow-Local-study}
}
```
