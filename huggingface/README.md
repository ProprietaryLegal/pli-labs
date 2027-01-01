# Hugging Face Releases

This directory contains the public Hugging Face documentation used for PLI
Labs model repositories.

<!-- pli:blurb:start -->

> Published by [PLI Labs](https://proprietarylegal.ai/labs.html), the open research arm of [Proprietary Legal Intelligence](https://proprietarylegal.ai). PLI builds AI systems around a legal organization's own work product, combining retrieval, staged workflows, validation, and attorney review. Visit [proprietarylegal.ai](https://proprietarylegal.ai) to explore our work and discuss what your organization needs.

<!-- pli:blurb:end -->

## Documentation Boundary

The Hugging Face cards are public-facing release documents. They should include
model purpose, intended use, limitations, license boundary, privacy boundary,
website links, and repository links. They should not include:

- private hostnames, IP addresses, ports, or local paths;
- exact internal GPU topology or fleet inventory;
- failure runbooks or recovery recipes;
- raw benchmark rows that reveal deployment capacity;
- client material, privileged work product, or private prompts;
- secrets, credentials, or tokens.

## Published Repositories

### Megaspeed Honeypot builds

For DeepSeek V-12, the [V100 Megaspeed Honeypot engine](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine#run-it) makes its pack from DeepSeek’s own checkpoint (`scripts/deepseek.sh`) and, with `PICTURES=1`, reads pictures too. The converted files below are for the package of December 28, 2026, from before that engine.

- [V100 Megaspeed Honeypot V-12 · DeepSeek V4.1 Flash 1214, converted weights for the package of December 28](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4)
- [V100 Megaspeed Honeypot V-8 · DeepSeek V4.1 Flash 1214, EXL3](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4)
- [V100 Megaspeed Honeypot V-4 · DeepSeek V4.1 Flash 1214, NVFP4 with host memory](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4)
- [DGX Megaspeed Honeypot · DeepSeek V4.1 Flash 1214 on two Sparks](https://huggingface.co/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2)
- [V100 Megaspeed Honeypot V-12 · Inkling 2 Small](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4)

### Model pruning and tokenizer work

- [Qwen3.5-104b-a10b-LegalReap](https://huggingface.co/ProprietaryLegal/Qwen3.5-104b-a10b-LegalReap)
- [Qwen3.5-91b-a10b-LegalReap-Layerdrop6](https://huggingface.co/ProprietaryLegal/Qwen3.5-91b-a10b-LegalReap-Layerdrop6)
- [MiniMax-M2.7 Legal REAP 0.35 GGUF](https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.35-gguf)
- [MiniMax-M2.7 Legal REAP 0.45 GGUF](https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.45-gguf)
- [MiniMax-M2.7 REAP 172B-A10B Q4_K_M GGUF](https://huggingface.co/ProprietaryLegal/minimax-m2.7-reap-172b-a10b-q4-k-m-gguf)

- [MiniMax-M2.7 adaptive BASE](https://huggingface.co/ProprietaryLegal/MiniMax-2.7-LegalReapV2Adaptive-BASE)
- [MiniMax-M3 Legal REAP 0.22](https://huggingface.co/ProprietaryLegal/minimax-m3-legal-reap-0.22)
- [MiniMax-M3 Legal REAP 0.25](https://huggingface.co/ProprietaryLegal/minimax-m3-legal-reap-0.25)
- [Qwen3.8-27B-CJK-Trim](https://huggingface.co/ProprietaryLegal/Qwen3.8-27B-CJK-Trim)

### Earlier packages and research

Superseded or merged elsewhere, kept as a record; each page names what to use now:

- [Volta Max uPLIft](https://huggingface.co/ProprietaryLegal/Volta-Max-uPLIft-FP4-DeepSeek-V4.1-Flash-1017-hot_iq-8xV100-SXM2-PP2xTP4)
- [Volta Full NVFP4](https://huggingface.co/ProprietaryLegal/Volta-Full-NVFP4-DeepSeek-V4.1-Flash-8xV100)
- [Volta sPLIt](https://huggingface.co/ProprietaryLegal/Volta-sPLIt-DeepSeek-V4.1-Flash-1017-8xV100-GGUF)
- [deepseek-v4.1-flash-sm70](https://huggingface.co/ProprietaryLegal/deepseek-v4.1-flash-sm70)
- [sm70-fp8-block32-kernels](https://huggingface.co/ProprietaryLegal/sm70-fp8-block32-kernels)
- [1cat-vllm-sm70-fork](https://huggingface.co/ProprietaryLegal/1cat-vllm-sm70-fork)
- [DeepSeek-V4-Flash-V100](https://huggingface.co/ProprietaryLegal/DeepSeek-V4-Flash-V100)

DGX sPLIce, the build for two DGX Sparks retired on November 5, 2026, and its parts:

- [DeepSeek-V4.1-Flash on two DGX Sparks (collection)](https://huggingface.co/collections/ProprietaryLegal/deepseek-v41-flash-on-two-dgx-sparks)
- [DeepSeek-V4.1-Flash-1017-EXL3-2.75bpw-LegalWeighted-DGX-Spark](https://huggingface.co/ProprietaryLegal/DeepSeek-V4.1-Flash-1017-EXL3-2.75bpw-LegalWeighted-DGX-Spark)
- [DeepSeek-V4.1-Flash-2xDGX-Spark-x86-offload](https://huggingface.co/ProprietaryLegal/DeepSeek-V4.1-Flash-2xDGX-Spark-x86-offload)
- [dsv41-spark-offload-findings](https://huggingface.co/ProprietaryLegal/dsv41-spark-offload-findings)
- [dsv41-exact-acceptance-ceiling](https://huggingface.co/ProprietaryLegal/dsv41-exact-acceptance-ceiling)
- [dsv41-remote-engram-rdma](https://huggingface.co/ProprietaryLegal/dsv41-remote-engram-rdma)
- [dsv41-remote-dspark-drafter-3090](https://huggingface.co/ProprietaryLegal/dsv41-remote-dspark-drafter-3090)
- [dsv41-dspark-drafter-tp2-nvlink](https://huggingface.co/ProprietaryLegal/dsv41-dspark-drafter-tp2-nvlink)
- [dsv41-native-1017-drafter-sm86](https://huggingface.co/ProprietaryLegal/dsv41-native-1017-drafter-sm86)
- [dsv41-async-hostflag-handoff](https://huggingface.co/ProprietaryLegal/dsv41-async-hostflag-handoff)
- [ofl-rdma-transport](https://huggingface.co/ProprietaryLegal/ofl-rdma-transport)
- [dsv41-longctx-bench-tools](https://huggingface.co/ProprietaryLegal/dsv41-longctx-bench-tools)
- [dsv41-kv-page-packing-1m](https://huggingface.co/ProprietaryLegal/dsv41-kv-page-packing-1m)
- [dsv41-offload](https://huggingface.co/ProprietaryLegal/dsv41-offload)
- [dsv41-window-harness](https://huggingface.co/ProprietaryLegal/dsv41-window-harness)
- [dsv41-sampled-drafting](https://huggingface.co/ProprietaryLegal/dsv41-sampled-drafting)

Recipes and data:

- [swift-1.5-27b-v100-serving](https://huggingface.co/ProprietaryLegal/swift-1.5-27b-v100-serving) (Swift 1.5 on four V100s with 1Cat-vLLM 1.5.1)
- [pli-local-llm-serving-results](https://huggingface.co/datasets/ProprietaryLegal/pli-local-llm-serving-results) (dataset: speeds on four RTX 3090s; [recipes and patches](https://github.com/Mermiges/pli-local-llm-serving))

## Model Card Sources

- [Qwen3.5-104b-a10b-LegalReap/README.md](Qwen3.5-104b-a10b-LegalReap/README.md)
- [Qwen3.5-91b-a10b-LegalReap-Layerdrop6/README.md](Qwen3.5-91b-a10b-LegalReap-Layerdrop6/README.md)

## Public Links

- Website: https://proprietarylegal.com
- Research site: https://proprietarylegal.ai
- GitHub: https://github.com/ProprietaryLegal/pli-labs
- Contact: https://proprietarylegal.ai/contact.html

<!-- pli:footer:start -->

---

## About PLI Labs

“Your proprietary work product is your proprietary intelligence.” PLI Labs is the open research arm of Proprietary Legal Intelligence. We publish legal model prunes, serving recipes for owned hardware, and open-source tools so readers can inspect our methods and test our claims before hiring us.

Founded by a practicing trial lawyer, PLI builds AI systems around a legal organization's own work product: retrieval, staged workflows, validation, and attorney review. The approach grew from systems running on live matters in a litigation practice. Our consulting work supports deployment through approved frontier APIs, private cloud, or open-weight models on hardware you own. Explore the research or contact us about your organization's work.

[Website](https://proprietarylegal.ai) · [PLI Labs](https://proprietarylegal.ai/labs.html) · [Research](https://proprietarylegal.ai/research/index.html) · [GitHub](https://github.com/ProprietaryLegal) · [Hugging Face](https://huggingface.co/ProprietaryLegal) · [Contact](https://proprietarylegal.ai/contact.html)

Proprietary Legal Intelligence LLC is a technology consultancy, not a law firm, and does not provide legal services or legal advice.

<!-- pli:footer:end -->
