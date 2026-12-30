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
- [V100 Megaspeed Honeypot engine](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine) - our own serving engine for Tesla V100 cards, in Rust and CUDA, one for all our models. It runs
  DeepSeek V4.1 Flash on twelve cards and Muse Glimmer 1.5 on one, two or four; the others follow. One script builds and starts it.
- [Swift 1.5 on 4x V100](https://github.com/ProprietaryLegal/swift-1.5-v100) - 1Cat-vLLM 1.5.1 serving recipe for
  Swift 1.5 (a Qwen3.8-27B fine-tune) on four V100-SXM2-32GB, and a blind A/B against Qwen3.8-27B: same quality on six
  legal-drafting tasks at about half the reasoning ([Hugging Face](https://huggingface.co/ProprietaryLegal/swift-1.5-27b-v100-serving)).
- [Muse Glimmer Megaspeed Honeypot V-1 to V-8](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-1-to-V-8-Muse-Glimmer-1.5-30B-NVFP4-1-to-8x32GB) - Meta's 30B model on one, two, four or eight V100s of 32 GB: 1CatRT with changes of ours.
  One script builds and starts it.
- [Qwen4 Megaspeed Honeypot V-4](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB) - Qwen4-35B-A3B on four V100s of 16 GB, with or without NVLink: 1CatRT with changes of ours
  (measured on 32 GB cards held to 16 GB; a user has run it on four real 16 GB cards). One script builds and starts it.
- [NemoChonk Megaspeed Honeypot V-4](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4) - NemoChonk-Nano 95B on four V100s in Mistral's own 4-bit weights: 1CatRT with
  18 kernels of ours. One script builds and starts it.
- [Inkling Megaspeed Honeypot V-12](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4) — a text server for Inkling 2 Small on twelve 32 GB V100s on three NVLink boards. We include the engine, CUDA kernels, converter, test suite and [measurements](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4#measurements). One script builds and starts it. See the [model files](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4) and [the story behind the build](https://proprietarylegal.github.io/volta-v100-research/posts/inkling-2-small.html).
- [DeepSeek Megaspeed Honeypot V-12](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4) - DeepSeek-V4.1-Flash-1214 on twelve V100s, on our own engine. At 128K on December 29, one chat read its prompt at 15,239 tokens/s and wrote 360 for code and 213 for prose. The first token arrived in 8.6 seconds. Eight cards ran at a 185 W limit and four at 200 W.
- [DeepSeek Megaspeed Honeypot V-8](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4) - the same model on eight V100s: 7,449 of the 15,360 routed experts in the model's own 4-bit form, the others in EXL3 at 2.4 bits, most of them encoded by us
  ([model card](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4)). It replaces
  [Volta sPLIt](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/tree/volta-split-1017), the build of November 2026. Two other builds of that month are superseded too and kept as a record: [Volta Max uPLIft](https://github.com/ProprietaryLegal/Volta-Max-uPLIft-FP4-DeepSeek-V4.1-Flash-1017-NVFP4-8xV100-SXM2-PP2xTP4) and [Volta Full NVFP4](https://github.com/ProprietaryLegal/Volta-Full-NVFP4-DeepSeek-V4.1-Flash-8xV100).
- [DeepSeek Megaspeed Honeypot V-4](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4) - the same model on four V100s: every routed expert in the model's own 4-bit form, all of them in host memory, two fifths on the cards as well; the processor computes
  what a round of writing misses. One script builds and starts it.
- [DGX Megaspeed Honeypot](https://github.com/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2) - the same model on two DGX Sparks.
- **Retired, replaced by the DGX Megaspeed Honeypot:** [DGX sPLIce: DeepSeek-V4.1-Flash on 2× DGX Spark + 2x RTX 3090 drafter, x86 offload](research/dgx-spark-offload/README.md) - x86 Engram and RTX 3090
  drafter offload, async handoff, long-context tools, and exact acceptance-ceiling analysis.
  [DGX sPLIce source](https://github.com/ProprietaryLegal/DGX-sPLIce-DeepSeek-V4.1-Flash-2xDGX-Spark-2xRTX3090-drafter-x86-offload) ·
  [Hugging Face collection](https://huggingface.co/collections/ProprietaryLegal/deepseek-v41-flash-on-two-dgx-sparks-6adab604a517b426ded3916e). Standalone repositories are canonical; hub folders are snapshots.
  - [Async host-flag handoff](https://github.com/ProprietaryLegal/dsv41-async-hostflag-handoff) · [HF](https://huggingface.co/ProprietaryLegal/dsv41-async-hostflag-handoff).
  - [Remote RTX 3090 drafter](https://github.com/ProprietaryLegal/dsv41-remote-dspark-drafter-3090) · [HF](https://huggingface.co/ProprietaryLegal/dsv41-remote-dspark-drafter-3090).
  - [NVLink two-card drafter](https://github.com/ProprietaryLegal/dsv41-dspark-drafter-tp2-nvlink) · [HF](https://huggingface.co/ProprietaryLegal/dsv41-dspark-drafter-tp2-nvlink).
  - [Remote Engram](https://github.com/ProprietaryLegal/dsv41-remote-engram-rdma) · [HF](https://huggingface.co/ProprietaryLegal/dsv41-remote-engram-rdma).
  - [ofl RDMA/TCP transport](https://github.com/ProprietaryLegal/ofl-rdma-transport) · [HF](https://huggingface.co/ProprietaryLegal/ofl-rdma-transport).
  - [Native drafter on SM86](https://github.com/ProprietaryLegal/dsv41-native-1017-drafter-sm86) · [HF](https://huggingface.co/ProprietaryLegal/dsv41-native-1017-drafter-sm86).
  - [Long-context benchmark tools](https://github.com/ProprietaryLegal/dsv41-longctx-bench-tools) · [HF](https://huggingface.co/ProprietaryLegal/dsv41-longctx-bench-tools).
  - [Exact acceptance ceiling](https://github.com/ProprietaryLegal/dsv41-exact-acceptance-ceiling) · [HF](https://huggingface.co/ProprietaryLegal/dsv41-exact-acceptance-ceiling).
  - [DGX sPLIce (full stack)](https://github.com/ProprietaryLegal/DGX-sPLIce-DeepSeek-V4.1-Flash-2xDGX-Spark-2xRTX3090-drafter-x86-offload) · [HF](https://huggingface.co/ProprietaryLegal/DeepSeek-V4.1-Flash-2xDGX-Spark-x86-offload).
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
