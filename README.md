### Hi, I'm BlivionIaG 👋

I make local LLM inference fast on hardware people gave up on. Most of my time goes into **AMD RDNA2 (gfx1030)**, especially the Radeon PRO V620 (HIP kernels, low-bit quantization, vLLM serving, drivers and tuning), and reviving the **NVIDIA Jetson AGX Xavier (Volta `sm_72`)** with mainline Linux 7.x, CUDA 12.6/13, and an open-source Rust GPU driver. I also maintain the **[opengfx1030](https://github.com/opengfx1030)** fork of vLLM and the community wiki around it.

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![HIP / ROCm](https://img.shields.io/badge/HIP%20%2F%20ROCm-ED1C24?style=flat-square&logo=amd&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Zig](https://img.shields.io/badge/Zig-F7A41D?style=flat-square&logo=zig&logoColor=black)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

### 🔥 LLM inference on AMD RDNA

| Project | What it does |
|---|---|
| **[opengfx1030/vllm-rdna](https://github.com/opengfx1030/vllm-rdna)** | RDNA-centric fork of vLLM with gfx1030 HIP kernels, TunableOp rows and serving recipes for the Radeon PRO V620. |
| **[hix2](https://github.com/BlivionIaG/hix2)** | Zero-ROCm, bare-metal Zig inference engine for gfx1030: talks to `/dev/kfd` directly, offline Wave32 kernels, tensor parallel 1/2/4, OpenAI and Anthropic compatible server. |
| **[hi2](https://github.com/BlivionIaG/hi2)** | Quantizer for the HI2 low-bit weight format (mixed INT2/3/4 rows, Hadamard rotation, GPTQ + QAD), served natively on RDNA2/RDNA3. |

### ⚡ Reviving Jetson AGX Xavier (Volta `sm_72`)

Taking the EOL JetPack 5 (`Linux 5.10` / `CUDA 11.4`) AGX Xavier to mainline **Linux 7.3.6**, Arch Linux ARM, **CUDA 12.6 & 13.0**, GPUDirect Storage, and a zero-`libcuda` open-source Rust GPU driver (all NVIDIA artifacts remain strictly fetch-only):

| Project | What it does |
|---|---|
| **[xavier-forall](https://github.com/BlivionIaG/xavier-forall)** ⭐ | Meta-repo, compatibility matrix, feature/coverage tracker (`COVERAGE.md`) and release-audit CLI across the whole Xavier stack. |
| **[xavier-os](https://github.com/BlivionIaG/xavier-os)** · **[xavier-dev](https://github.com/BlivionIaG/xavier-dev)** | Reproducible Arch Linux ARM + Omarchy + mainline Linux `7.3.6` + fetch-only CUDA `12.6.85` distribution (`v0.2.5`) and full engineering/research workbench. |
| **[nvdriver](https://github.com/BlivionIaG/nvdriver/tree/feat/arm64-xavier-gv11b)** | ARM64 + internal `Tegra194 GV11B` port of the open-source Rust GPU driver: live-verified Stages `0–5` on Xavier silicon (`PMU HS ACR` + `GR`) plus a zero-`libcuda.so.1` compute shim running `Inkling-2` & `LFM3` bit-exact. |
| **[volta-forever](https://github.com/BlivionIaG/volta-forever/tree/feat/aarch64-xavier-sm72)** | `aarch64` `sm_72` port enabling CUDA `13.0.2`, software `bf16tc` Tensor Cores, and modern `llama.cpp` on Volta. |
| **[xavier-lite](https://github.com/BlivionIaG/xavier-lite)** | PagedAttention-lite W4A16 LLM inference server with native `sm_72` AWQ GEMM and paged GQA FlashAttention kernels. |
| **[xavier-nvml](https://github.com/BlivionIaG/xavier-nvml)** · **[xcufile](https://github.com/BlivionIaG/xcufile)** · **[xavier-tools](https://github.com/BlivionIaG/xavier-tools)** | Clean-room Apache-2.0 userspace stack: zero-CMA `libnvidia-ml.so.1` / `nvidia-smi`, synchronous GPUDirect Storage (`cuFile*` over `nvidia-fs` on `64 KiB` Linux `7.3.6`), V4L2 M2M `NVENC`/`NVDEC`/`VIC` CLI, and mainline power/fan/EMC controls. |
| **[TensorFold](https://github.com/BlivionIaG/TensorFold/tree/feat/xavier-sm72-lfm3-omni)** | Volta `sm_72` CUDA & Vulkan compute port (`Inkling-2-Mini-HI2`, `LFM3-1.7B` W8A8 + DSpark, `LFM3-Omni-2B` vision). |

### 📚 Guides and docs

| Project | What it does |
|---|---|
| **[gfx1030-wiki](https://github.com/BlivionIaG/gfx1030-wiki)** ⭐ | Community wiki for running LLMs on gfx1030 GPUs: V620 tuning, PCIe P2P and vLLM. [Read it →](https://blivioniag.github.io/gfx1030-wiki/) |
| **[v620_toolbox](https://github.com/BlivionIaG/v620_toolbox)** ⭐ | Validated recipes for the V620: unlocking the power cap below 250 W and enabling GPU-to-GPU PCIe P2P on Fedora and Ubuntu. |
| **[rdna-hip-wiki](https://github.com/BlivionIaG/rdna-hip-wiki)** | Engineering notes on RDNA silicon, HIP kernels, toolchains and the vllm-rdna fork. |

### 🛠️ Tooling

| Project | What it does |
|---|---|
| **[hf-mirror](https://github.com/BlivionIaG/hf-mirror)** | Single-binary Rust cache for the Hugging Face Hub: download each model once for your whole network, XET-aware and checksum-verified. |

---

💬 Come talk gfx1030 in the [community Discord](https://discord.gg/mESex2aBp).
