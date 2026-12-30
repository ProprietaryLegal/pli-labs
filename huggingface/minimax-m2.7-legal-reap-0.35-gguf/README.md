---
license: other
license_name: minimax-non-commercial
license_link: https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.35-gguf/blob/main/LICENSE
pipeline_tag: text-generation
language:
- en
tags:
- gguf
- llama.cpp
- minimax
- minimax-m2.7
- legal-ai
- mixture-of-experts
- reap
- expert-pruning
base_model: MiniMaxAI/MiniMax-M2.7
library_name: llama.cpp
base_model_relation: quantized
---

# MiniMax-M2.7 Legal REAP 0.35 GGUF

<!-- pli:blurb:start -->

> Published by [PLI Labs](https://proprietarylegal.ai/labs.html), the open research arm of [Proprietary Legal Intelligence](https://proprietarylegal.ai). PLI builds AI systems around a legal organization's own work product, combining retrieval, staged workflows, validation, and attorney review. Visit [proprietarylegal.ai](https://proprietarylegal.ai) to explore our work and discuss what your organization needs.

<!-- pli:blurb:end -->

This Q8_0 GGUF is a single-file quantization of MiniMax-M2.7 Legal REAP 0.35 for local evaluation.
PLI Labs used legal work to rank and prune the routed experts in
[MiniMax-M2.7](https://huggingface.co/MiniMaxAI/MiniMax-M2.7).
The GGUF keeps 167 experts per layer and selects eight per token.

**No legal benchmark scores are published for this GGUF.** Test drafting,
review and source accuracy on the quantized file itself. A lawyer must
check facts and citations. Do not rely on it for unsupervised legal advice.

## File

`minimax-m2.7-legal-reap-0.35.Q8_0.gguf` contains the model, tokenizer and
chat template. Use a GGUF runtime with `minimax-m2` support, such as llama.cpp.
The file takes 160 GB (149 GiB) of memory. The history of a chat comes on top.

```bash
hf download ProprietaryLegal/minimax-m2.7-legal-reap-0.35-gguf minimax-m2.7-legal-reap-0.35.Q8_0.gguf --local-dir .
llama-server -m minimax-m2.7-legal-reap-0.35.Q8_0.gguf -c 32768 -ngl 99
```

The [0.45 file](https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.45-gguf) keeps 141 experts per layer and is 24 GB smaller.
Both date from June 2026. The newer [adaptive prune](https://huggingface.co/ProprietaryLegal/MiniMax-2.7-LegalReapV2Adaptive-BASE) of July 2026 has a Q8_0 file of 189 GB.
We publish no comparison of the three. All our prunes are in [one collection](https://huggingface.co/collections/ProprietaryLegal/legal-reap-prunes-minimax-and-qwen-6adb78fc5dfb6f3e251dccfa).

This file was made from our own 0.35 prune of MiniMax-M2.7, whose unquantized BF16 weights are no longer published.

[Pruning notes on GitHub](https://github.com/ProprietaryLegal/pli-labs/blob/main/reaps/minimax-m2.7-legal-reap-0.35/MODEL_CARD.md)

## Privacy Boundary

This release does not include client files, closed-client materials,
attorney-client communications, privileged work product, private prompts,
internal host details, local file paths, credentials, or tokens.

## License

**Built with MiniMax M2.7.** Keep the copyright and permission notices in the
[MiniMax Non-Commercial License](https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.35-gguf/blob/main/LICENSE) with copies.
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
