### Hi, I'm BlivionIaG 👋

I make local LLM inference fast on hardware people gave up on. Most of my time goes into **AMD RDNA2 (gfx1030)**, especially the Radeon PRO V620: HIP kernels, low-bit quantization, vLLM serving, and the drivers and tuning underneath. I also maintain the **[opengfx1030](https://github.com/opengfx1030)** fork of vLLM and the community wiki around it.

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![HIP / ROCm](https://img.shields.io/badge/HIP%20%2F%20ROCm-ED1C24?style=flat-square&logo=amd&logoColor=white)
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
| **[hippihx](https://github.com/BlivionIaG/hippihx)** | HIP kernel op zoo for gfx1030 / gfx1100 / gfx900 with plan, bind and run tile contracts. |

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
