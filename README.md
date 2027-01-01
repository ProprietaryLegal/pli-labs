# pli-labs

![PLI Labs: big models on old cards. The Megaspeed Honeypots are here.](docs/img/banner.png)

<!-- pli:blurb:start -->

> Published by [PLI Labs](https://proprietarylegal.ai/labs.html), the open research arm of [Proprietary Legal Intelligence](https://proprietarylegal.ai). PLI builds AI systems around a legal organization's own work product, combining retrieval, staged workflows, validation, and attorney review. Visit [proprietarylegal.ai](https://proprietarylegal.ai) to explore our work and discuss what your organization needs.

<!-- pli:blurb:end -->

Public legal AI projects from Proprietary Legal Intelligence.

PLI Labs publishes legal-specific model work and legal AI tooling for lawyers
who want systems they can inspect, run locally, and evaluate against real legal
workflows.

The core idea is simple: most open model compression and pruning work is aimed
at coding. Legal drafting, long-form analysis, source-grounded summarization,
and judgment-heavy document work activate different capabilities. A legal model
release should explain what legal workload shaped it, what was intentionally
preserved, what was allowed to degrade, and what evidence supports the result.

Start here:

- [wiki/README.md](wiki/README.md) - public PLI Labs wiki and release thesis.
- [reaps/README.md](reaps/README.md) - what a legal REAP is and why it differs
  from coding-oriented REAPs.
- [huggingface/README.md](huggingface/README.md) - public Hugging Face release
  documentation and model-repository links.
- [research/qwen35-legal-reap/README.md](research/qwen35-legal-reap/README.md)
  - Qwen3.5 legal REAP research packet, public settings, and artifact
  inventory.
- [blog/proprietarylegal/README.md](blog/proprietarylegal/README.md) - public
  blog prose for ProprietaryLegal.com.
- [finetunes/README.md](finetunes/README.md) - how PLI thinks about legal
  finetunes after pruning.
- [tools/README.md](tools/README.md) - public tooling principles for legal AI
  pipelines.
- [PLI Custom Quant](https://github.com/ProprietaryLegal/pli-custom-quant) for Claude Code and Codex
  shows how to fit a model to your hardware, choose precision by measured error
  and check quality and speed on your own workload.
- [Volta V100 research](https://proprietarylegal.github.io/volta-v100-research/) ([source](https://github.com/ProprietaryLegal/volta-v100-research)) - every V100 build with its numbers in one
  table, what worked and what did not, how to write a kernel for the card, and the parts list.
- [PLI Volta Builder](https://github.com/ProprietaryLegal/pli-volta-builder) - the method behind the V100 builds, as a skill for coding agents.
- [v100-memory-clock](https://github.com/ProprietaryLegal/v100-memory-clock) - raising the memory clock of a V100 at every boot, with tests and results.
- [research/v100/README.md](research/v100/README.md) - V100 inference research of June and July 2026,
  public-safe benchmark summaries, and testing standards.
- [research/b70/README.md](research/b70/README.md) - Intel Arc Pro B70
  inference research, sanitized stack findings, and legal-context benchmark
  bands.

## Megaspeed Honeypot builds

The number after V is the number of cards. The first four run on [our own engine](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine), version 5.2, in Rust on the processor and CUDA on the cards. DeepSeek runs on it on four cards too; we are still making that faster.

- [V100 Megaspeed Honeypot V-12 · DeepSeek V4.1 Flash 1214](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4). At 128K, one chat reads 16,474 tokens a second and writes 373 on code or 222 on prose. The first token arrives after 8.0 seconds. Measured January 1, 2027. The [converted weights](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4) go with the package of December 28, 2026, from before our engine.
- [V100 Megaspeed Honeypot V-8 FP · DeepSeek V4.1 Flash 1214](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-FP-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-8x32GB-PP2xTP4), with every expert in full in the computer's memory. One chat reads 8,854 tokens a second at 128K and writes 360 on code after 8K. Measured January 1, 2027.
- [V100 Megaspeed Honeypot V-4 · Qwen4-35B-A3B](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB), with 16 GB used of each card. One chat reads 19,389 tokens a second at 120K and writes 663 on code. Measured December 31, 2026 on 32 GB cards held to 16 GB. One V100 with 32 GB is enough too: it reads 6,536 tokens a second and writes 288 on code, measured January 1, 2027.
- [V100 Megaspeed Honeypot V-1 to V-4 · Muse Glimmer 1.5 30B](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-1-to-V-4-Muse-Glimmer-1.5-30B-NVFP4-1-to-4x32GB). Four V100s read a 30K prompt at 4,612 tokens a second. One chat writes code at 399 tokens a second after about 1,000 tokens. Measured December 30, 2026.

### More Megaspeed Honeypots

These are not on that engine yet. Each page names its server under its credits.

- [V100 Megaspeed Honeypot V-8 · DeepSeek V4.1 Flash 1214](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4) keeps all 15,360 experts on eight cards. We kept 7,449 in DeepSeek’s 4-bit form and used EXL3 for the rest. [Model files](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4)
- [V100 Megaspeed Honeypot V-4 · DeepSeek V4.1 Flash 1214](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4) keeps every routed expert in the computer’s memory in DeepSeek’s 4-bit form and two fifths on the cards as well. [Model files](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4)
- [V100 Megaspeed Honeypot V-4 · Mistral 5 Nano](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4) runs NemoChonk-Nano 95B on four 32 GB V100s with 18 kernels of ours.
- [DGX Megaspeed Honeypot · DeepSeek V4.1 Flash 1214](https://github.com/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2) runs on two DGX Sparks with TensorFold. [Model files](https://huggingface.co/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2)
- [V100 Megaspeed Honeypot V-12 · Inkling 2 Small](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4) runs on three NVLink boards of four cards each. [Model files](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4) · [How we built it](https://proprietarylegal.github.io/volta-v100-research/posts/inkling-2-small.html)

### Earlier work

- [Swift 1.5 on four V100s](https://github.com/ProprietaryLegal/swift-1.5-v100) uses 1Cat-vLLM 1.5.1 with UkisAI’s Qwen3.8-27B fine-tune. [Model card](https://huggingface.co/ProprietaryLegal/swift-1.5-27b-v100-serving)
- The November builds used DeepSeek-V4.1-Flash-1017. We keep [Volta Max uPLIft](https://github.com/ProprietaryLegal/Volta-Max-uPLIft-FP4-DeepSeek-V4.1-Flash-1017-NVFP4-8xV100-SXM2-PP2xTP4/tree/7ccbffd782da9239582e56ce165b01593d6fe71e), [Volta Full NVFP4](https://github.com/ProprietaryLegal/Volta-Full-NVFP4-DeepSeek-V4.1-Flash-8xV100) and [Volta sPLIt](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/tree/volta-split-1017) as research records.
- The [July recipe](https://github.com/ProprietaryLegal/deepseek-v4-flash-v100) runs DeepSeek V4 Flash with llama.cpp.
- [DGX sPLIce](https://github.com/ProprietaryLegal/DGX-sPLIce-DeepSeek-V4.1-Flash-2xDGX-Spark-2xRTX3090-drafter-x86-offload) served DeepSeek-V4.1-Flash-1017 on two DGX Sparks with an x86 host and two RTX 3090s. We retired it on November 5, 2026. [Research notes](research/dgx-spark-offload/README.md) · [Model card](https://huggingface.co/ProprietaryLegal/DeepSeek-V4.1-Flash-2xDGX-Spark-x86-offload) · [Hugging Face collection](https://huggingface.co/collections/ProprietaryLegal/deepseek-v41-flash-on-two-dgx-sparks)
  The separate repositories hold the source. The folders here are snapshots.
  - [Async host-flag handoff](https://github.com/ProprietaryLegal/dsv41-async-hostflag-handoff) · [HF](https://huggingface.co/ProprietaryLegal/dsv41-async-hostflag-handoff).
  - [Remote RTX 3090 drafter](https://github.com/ProprietaryLegal/dsv41-remote-dspark-drafter-3090) · [HF](https://huggingface.co/ProprietaryLegal/dsv41-remote-dspark-drafter-3090).
  - [NVLink two-card drafter](https://github.com/ProprietaryLegal/dsv41-dspark-drafter-tp2-nvlink) · [HF](https://huggingface.co/ProprietaryLegal/dsv41-dspark-drafter-tp2-nvlink).
  - [Remote Engram](https://github.com/ProprietaryLegal/dsv41-remote-engram-rdma) · [HF](https://huggingface.co/ProprietaryLegal/dsv41-remote-engram-rdma).
  - [ofl RDMA/TCP transport](https://github.com/ProprietaryLegal/ofl-rdma-transport) · [HF](https://huggingface.co/ProprietaryLegal/ofl-rdma-transport).
  - [Native drafter on SM86](https://github.com/ProprietaryLegal/dsv41-native-1017-drafter-sm86) · [HF](https://huggingface.co/ProprietaryLegal/dsv41-native-1017-drafter-sm86).
  - [Long-context benchmark tools](https://github.com/ProprietaryLegal/dsv41-longctx-bench-tools) · [HF](https://huggingface.co/ProprietaryLegal/dsv41-longctx-bench-tools).
  - [Exact acceptance ceiling](https://github.com/ProprietaryLegal/dsv41-exact-acceptance-ceiling) · [HF](https://huggingface.co/ProprietaryLegal/dsv41-exact-acceptance-ceiling).
  - [Offload findings](https://github.com/ProprietaryLegal/dsv41-spark-offload-findings) · [HF](https://huggingface.co/ProprietaryLegal/dsv41-spark-offload-findings).
  - [KV page packing](https://github.com/ProprietaryLegal/dsv41-kv-page-packing-1m) · [HF](https://huggingface.co/ProprietaryLegal/dsv41-kv-page-packing-1m).
  - [Progress report of October 2026](https://github.com/ProprietaryLegal/deepseek-v41-flash-2x-dgx-spark-progress).
  - **2026-10-27:** [full source (all branches)](https://github.com/ProprietaryLegal/dsv41-offload) · [measurement harness](https://github.com/ProprietaryLegal/dsv41-window-harness) · [sampled drafting (PP4)](https://github.com/ProprietaryLegal/dsv41-sampled-drafting) · [status and lessons](research/dgx-spark-offload/2026-10-27-status-and-code.md).

- **Forks we keep of other people's work:** for the V100 [1Cat-vLLM](https://github.com/ProprietaryLegal/1Cat-vLLM), [v100-skinny](https://github.com/ProprietaryLegal/v100-skinny) and
  [deepseek-v4.1-v100](https://github.com/ProprietaryLegal/deepseek-v4.1-v100); for the DGX Spark [the two-Spark recipe by MiaAI-Lab](https://github.com/ProprietaryLegal/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks), [sparkmodelbench](https://github.com/ProprietaryLegal/sparkmodelbench),
  [dgx-spark-deepseek-v41](https://github.com/ProprietaryLegal/dgx-spark-deepseek-v41) and [deepseek-v41-1017-dgx-spark](https://github.com/ProprietaryLegal/deepseek-v41-1017-dgx-spark); and [tessera](https://github.com/ProprietaryLegal/tessera), an inference engine by Kindling AI.

## Repository Boundaries

- PLI Labs is distinct from private law-practice automation and client work.
- Public-release work should be separable from private client materials,
  attorney-client communications, and privileged work product.
- Do not add private client records, closed-client materials, credentials, tokens,
  or machine-local secrets to this repo.

## Current Status

The [MiniMax-M2.7 and Qwen3.5 Legal REAP releases](reaps/README.md) are for
supervised research. No legal benchmark scores are published for the
MiniMax 0.35 and 0.45 checkpoints, their Q8_0 files, the 104B Qwen prune
or the 91B Layerdrop6 derivative. File checks establish what was released.
Legal accuracy remains unverified.

## Links

- Website: https://proprietarylegal.com
- Research site: https://proprietarylegal.ai

<!-- pli:footer:start -->

---

## About PLI Labs

“Your proprietary work product is your proprietary intelligence.” PLI Labs is the open research arm of Proprietary Legal Intelligence. We publish legal model prunes, serving recipes for owned hardware, and open-source tools so readers can inspect our methods and test our claims before hiring us.

Founded by a practicing trial lawyer, PLI builds AI systems around a legal organization's own work product: retrieval, staged workflows, validation, and attorney review. The approach grew from systems running on live matters in a litigation practice. Our consulting work supports deployment through approved frontier APIs, private cloud, or open-weight models on hardware you own. Explore the research or contact us about your organization's work.

[Website](https://proprietarylegal.ai) · [PLI Labs](https://proprietarylegal.ai/labs.html) · [Research](https://proprietarylegal.ai/research/index.html) · [GitHub](https://github.com/ProprietaryLegal) · [Hugging Face](https://huggingface.co/ProprietaryLegal) · [Contact](https://proprietarylegal.ai/contact.html)

Proprietary Legal Intelligence LLC is a technology consultancy, not a law firm, and does not provide legal services or legal advice.

<!-- pli:footer:end -->
