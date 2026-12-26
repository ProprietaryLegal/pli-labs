---
license: other
license_name: minimax-non-commercial
license_link: https://huggingface.co/ProprietaryLegal/minimax-m2.7-reap-172b-a10b-q4-k-m-gguf/blob/main/LICENSE
pipeline_tag: text-generation
language:
- en
tags:
- gguf
- llama.cpp
- minimax
- minimax-m2.7
- mixture-of-experts
- reap
- expert-pruning
- legal-ai
- b70
base_model: saricles/MiniMax-M2.7-REAP-172B-A10B-BF16
library_name: llama.cpp
base_model_relation: quantized
---

# MiniMax-M2.7 REAP 172B-A10B Q4_K_M GGUF

<!-- pli:blurb:start -->

> Published by [PLI Labs](https://proprietarylegal.ai/labs.html), the open research arm of [Proprietary Legal Intelligence](https://proprietarylegal.ai). PLI builds AI systems around a legal organization's own work product, combining retrieval, staged workflows, validation, and attorney review. Visit [proprietarylegal.ai](https://proprietarylegal.ai) to explore our work and discuss what your organization needs.

<!-- pli:blurb:end -->

This Q4_K_M GGUF is a quantization of the 172B MiniMax-M2.7 prune.
It matches the file distributed by
[exdysa](https://huggingface.co/exdysa/MiniMax-M2.7-REAP-172B-A10B-GGUF).
The [BF16 prune](https://huggingface.co/saricles/MiniMax-M2.7-REAP-172B-A10B-BF16) by saricles
removed 25% of the routed experts in [MiniMax-M2.7](https://huggingface.co/MiniMaxAI/MiniMax-M2.7).
It keeps 192 per layer and routes each token to eight.

PLI Labs links this file from its Intel Arc Pro B70 serving research.
The published B70 launch profile covers a 122B-class model. Its speeds do
not apply to this file. No legal benchmark scores are published for this GGUF.

## Local evaluation

`MiniMax-M2.7-REAP-172B-A10B-Q4_K_M.gguf` is a single file with a tokenizer
and chat template. Use a GGUF runtime that supports `minimax-m2`.
Throughput depends on the hardware and runtime. Validate both before deployment.

For legal drafting, review or source analysis, have a lawyer check the record
and every citation. Do not use it for unsupervised advice or unchecked filings.

[B70 research on GitHub](https://github.com/ProprietaryLegal/pli-labs/tree/main/research/b70)

## Privacy Boundary

This release does not include client files, closed-client materials,
attorney-client communications, privileged work product, private prompts,
internal host details, local file paths, credentials, or tokens.

## License

**Built with MiniMax M2.7.** Keep the copyright and permission notices in the
[MiniMax Non-Commercial License](https://huggingface.co/ProprietaryLegal/minimax-m2.7-reap-172b-a10b-q4-k-m-gguf/blob/main/LICENSE) with copies.
Commercial use requires prior written authorization from MiniMax and the attribution above.
The prohibited uses in the appendix apply.

<!-- pli:footer:start -->

---

## About PLI Labs

“Your proprietary work product is your proprietary intelligence.” PLI Labs is the open research arm of Proprietary Legal Intelligence. We publish legal model prunes, serving recipes for owned hardware, and open-source tools so readers can inspect our methods and test our claims before hiring us.

Founded by a practicing trial lawyer, PLI builds AI systems around a legal organization's own work product: retrieval, staged workflows, validation, and attorney review. The approach grew from systems running on live matters in a litigation practice. Our consulting work supports deployment through approved frontier APIs, private cloud, or open-weight models on hardware you own. Explore the research or contact us about your organization's work.

[Website](https://proprietarylegal.ai) · [PLI Labs](https://proprietarylegal.ai/labs.html) · [Research](https://proprietarylegal.ai/research/index.html) · [GitHub](https://github.com/ProprietaryLegal) · [Hugging Face](https://huggingface.co/ProprietaryLegal) · [Contact](https://proprietarylegal.ai/contact.html)

Proprietary Legal Intelligence LLC is a technology consultancy, not a law firm, and does not provide legal services or legal advice.

<!-- pli:footer:end -->
