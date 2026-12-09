<p>
  <a href="https://raw.githubusercontent.com/PureTensorAI/.github/main/profile/banner-light.png?v=2#gh-light-mode-only"><img src="https://raw.githubusercontent.com/PureTensorAI/.github/main/profile/banner-light.png?v=2#gh-light-mode-only" alt="PureTensor. Intelligence, distilled. Line art of a curve, smooth on the BF16 side and quantized to NVFP4 blocks of 16 on the other." width="100%"></a>
  <a href="https://raw.githubusercontent.com/PureTensorAI/.github/main/profile/banner.png?v=2#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/PureTensorAI/.github/main/profile/banner.png?v=2#gh-dark-mode-only" alt="PureTensor. Intelligence, distilled. Line art of a curve, smooth on the BF16 side and quantized to NVFP4 blocks of 16 on the other." width="100%"></a>
</p>

A Delaware corporation, PureTensor, Inc. ([puretensor.ai](https://puretensor.ai)) uses NVIDIA's NVFP4 format to release 4-bit quantizations of open-weight language models on [Hugging Face](https://huggingface.co/PureTensorAI). The code and inference recipes for that work are kept in this GitHub organization.

### Inference recipes

- [puretensor-systems](https://github.com/PureTensorAI/puretensor-systems): measured one-command recipes for running open models on RTX PRO 6000 ([puretensor.systems](https://puretensor.systems)).
- [Ripple-65B-Preview-1x-RTX-PRO-6000](https://github.com/PureTensorAI/Ripple-65B-Preview-1x-RTX-PRO-6000): SGLang recipe for Ripple-65B Preview using NVFP4 and DFlash2 on one RTX PRO 6000.
- [Nanbeige4.3-33B-1x-RTX-PRO-6000-MaxQ](https://github.com/PureTensorAI/Nanbeige4.3-33B-1x-RTX-PRO-6000-MaxQ): running Nanbeige4.3-33B at 325 W on one RTX PRO 6000 Max-Q.

### Compute and storage

PureTensor runs quantization and inference on six 96 GB NVIDIA RTX PRO 6000 Blackwell GPUs. A 400 GbE link joins the two GPU hosts, which have 576 GB of VRAM between them.

| Node | Hardware | Role |
| --- | --- | --- |
| **TensorCore** | 32-core Threadripper PRO 9975WX · 512 GB system RAM | 4× RTX PRO 6000 Blackwell Max-Q · 384 GB VRAM |
| **fox0** | 32-core Threadripper 7970X · 256 GB system RAM | 2× RTX PRO 6000 Blackwell Workstation Edition · 192 GB VRAM |
| **fox1** | 64-core EPYC 7713 · 512 GB system RAM | CPU compute for Ray and K3s workloads |

Four **Ceph** hosts (arx1–arx4) provide about 173 TiB of raw storage across 20 OSDs. CephFS supplies shared files and RBD supplies block volumes.

**K3s** runs on 17 of the fleet’s 20 hosts. Three nodes run the control plane. The 14 workers comprise the three compute hosts above, the four Ceph hosts, six X11 nodes and coldiron. A separate remote host and two cloud web servers round out the fleet.

### Tools

- [ptask](https://github.com/PureTensorAI/ptask): written in Rust as a single binary, this task manager provides a CLI, TUI, Telegram bot, sync API and MCP surface for agents.
- [talax-dictation](https://github.com/PureTensorAI/talax-dictation): dictation for developers running local Whisper; it picks up your vocabulary and needs neither cloud nor subscription.
- [puremind-mac](https://github.com/PureTensorAI/puremind-mac): gives Claude Code, Codex and Cursor one local memory stored in Markdown files belonging to you.
- [DeepInfer](https://github.com/PureTensorAI/DeepInfer): a framework for DeepSeek model inference.

### Models

Open-model builds in 4-bit NVFP4 are published on Hugging Face at [huggingface.co/PureTensorAI](https://huggingface.co/PureTensorAI). Each is benchmarked against its BF16 original.

---

[Website](https://puretensor.ai) · [Hugging Face](https://huggingface.co/PureTensorAI) · [X](https://x.com/puretensorai) · [LinkedIn](https://www.linkedin.com/company/puretensor/)

PureTensor, Inc. · Delaware, United States
