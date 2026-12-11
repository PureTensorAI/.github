<p>
  <a href="https://raw.githubusercontent.com/PureTensorAI/.github/main/profile/observatory-day.webp#gh-light-mode-only"><img src="https://raw.githubusercontent.com/PureTensorAI/.github/main/profile/observatory-day.webp#gh-light-mode-only" width="100%" alt="PureTensor. An illustrated observatory on a basalt cliff above a glacial river."></a>
  <a href="https://raw.githubusercontent.com/PureTensorAI/.github/main/profile/observatory-night.webp#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/PureTensorAI/.github/main/profile/observatory-night.webp#gh-dark-mode-only" width="100%" alt="PureTensor. An illustrated observatory under the northern lights on a moonlit basalt cliff."></a>
</p>

**PureTensor** is the research lab behind [pureWRIGHT](https://puretensor.ai), a system of agents that share one memory and one approval policy. We use it to run PureTensor and publish our results, including the failures.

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

Our lab runs NVIDIA Blackwell GPUs, Ceph and Kubernetes in the UK, with disaster recovery in Iceland.

</details>

---

[All research](https://puretensor.ai/lab) · [LinkedIn](https://www.linkedin.com/company/puretensor/) · [X](https://x.com/puretensorai)

PureTensor, Inc. · Delaware, United States
