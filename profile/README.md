<p>
  <picture>
    <source media="(max-width: 900px)" srcset="https://raw.githubusercontent.com/PureTensorAI/.github/main/profile/puretensor-mobile.webp">
    <img src="https://raw.githubusercontent.com/PureTensorAI/.github/main/profile/puretensor.webp" width="100%" alt="PureTensor. Six NVIDIA Blackwell GPUs, 576 GB of total VRAM and a 400 GbE RDMA network.">
  </picture>
</p>

**PureTensor** is the research lab behind [pureWRIGHT](https://puretensor.ai), a system of agents that share one memory and one approval policy. We use it to run our company and [publish our results](https://puretensor.ai/lab), including the failures.

## Infrastructure

We quantise and run models on six NVIDIA RTX PRO 6000 Blackwell GPUs in the UK. At 96 GB per card, that’s 576 GB of VRAM across two hosts connected by 400 GbE. Our disaster recovery site is in Iceland.

| Host | Hardware and role |
| :--- | :--- |
| **TensorCore** | 4 × RTX PRO 6000 Max‑Q (384 GB VRAM) · 32‑core Threadripper PRO 9975WX · 512 GB RAM |
| **fox0** | 2 × RTX PRO 6000 Workstation Edition (192 GB VRAM) · 32‑core Threadripper 7970X · 256 GB RAM |
| **fox1** | 64‑core EPYC 7713 · 512 GB RAM · CPU compute for Ray and K3s |

**Ceph** provides about 173 TiB of raw storage across 20 OSDs on four hosts (arx1–arx4). We use CephFS for shared files and RBD for block volumes.

**Kubernetes (K3s)** runs on 17 of our 20 hosts. Three nodes run the control plane. The 14 workers are the three compute hosts, four Ceph hosts, six X11 nodes and coldiron. The remaining three hosts are a remote server and two cloud web servers.

## Inside pureWRIGHT

**[pureBOT](https://puretensor.ai/purebot)** plans a task, calls tools and checks the result.\
[Our coding agent passed 22 of 24 trials on one GPU](https://puretensor.ai/blog/a-whole-agent-on-one-graphics-card)

**[pureMIND](https://puretensor.ai/puremind)** records decisions and corrections in versioned files, each with a source and a trust level.\
[How we rebuild the memory index from Markdown](https://puretensor.ai/blog/sovereign-agent-memory-substrate)

**[pureMEND](https://puretensor.ai/puremend)** applies a proven fix, verifies recovery and records what happened.\
[An immune system for a GPU cluster](https://puretensor.ai/blog/immune-system-reflex-arc)

<details>
<summary><b>More papers from the lab</b></summary>

- [Click Accuracy Picks the Wrong Browser Agent](https://puretensor.ai/blog/click-accuracy-picks-the-wrong-browser-agent)
- [The Harness Is Part of the Model](https://puretensor.ai/blog/the-harness-is-part-of-the-model)
- [A Memory Layer With External Anchors](https://puretensor.ai/blog/memory-layer-with-external-anchors)
- [Both Stacks Retrieve, Neither Is Safe](https://puretensor.ai/blog/both-stacks-retrieve-neither-is-safe-memory-head-to-head-poisoning)

</details>

## Code and models

- **[pTask](https://github.com/PureTensorAI/ptask)** lets people and agents manage tasks from a terminal or through MCP.
- **[TalaX](https://github.com/PureTensorAI/talax-dictation)** turns speech into text on your device and learns your vocabulary from corrections.
- **[puretensor-systems](https://github.com/PureTensorAI/puretensor-systems)** pairs one-command recipes for open models with public benchmark runs.
- **[DeepInfer](https://github.com/PureTensorAI/DeepInfer)** is our fork of DeepSeek’s inference framework.

We test our [4-bit NVFP4 models on Hugging Face](https://huggingface.co/PureTensorAI) against the authors’ original BF16 weights.

<details>
<summary><b>Deployment and approvals</b></summary>

Run pureWRIGHT on hardware or cloud accounts you control. Use open models, a frontier model through your own account, or both.

You decide which actions an agent can take, which need a named person’s approval and which are off limits.

</details>

---

[All research](https://puretensor.ai/lab) · [LinkedIn](https://www.linkedin.com/company/puretensor/) · [X](https://x.com/puretensorai)

PureTensor, Inc. · Delaware, United States
