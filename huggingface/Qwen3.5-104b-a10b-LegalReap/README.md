---
license: apache-2.0
library_name: transformers
pipeline_tag: text-generation
language:
- en
tags:
- qwen
- qwen3.5
- legal-ai
- legal-reasoning
- mixture-of-experts
- reap
- expert-pruning
- text-generation
base_model: Qwen/Qwen3.5-122B-A10B
base_model_relation: finetune
---

# Qwen3.5-104b-a10b-LegalReap

<!-- pli:blurb:start -->

> Published by [PLI Labs](https://proprietarylegal.ai/labs.html), the open research arm of [Proprietary Legal Intelligence](https://proprietarylegal.ai). PLI builds AI systems around a legal organization's own work product, combining retrieval, staged workflows, validation, and attorney review. Visit [proprietarylegal.ai](https://proprietarylegal.ai) to explore our work and discuss what your organization needs.

<!-- pli:blurb:end -->

This is a text-only prune of [Qwen3.5-122B-A10B](https://huggingface.co/Qwen/Qwen3.5-122B-A10B).
PLI Labs removed 40 of 256 routed experts from every layer.
The checkpoint keeps all 48 layers and routes each token to eight experts per
layer. It preserves the base BPE vocabulary and merge order. Use the included
tokenizer because its added tokens and text splitting rules differ. It is for legal teams testing local drafting and review.

**No legal benchmark scores are published for this checkpoint.** Fluency
can hide mistakes in citations, long summaries and tool choices. Test whether
the model spots missing evidence. Have a lawyer verify every fact and
citation before relying on a draft. Do not use it for unsupervised advice.

## Changes by PLI Labs

Legal calibration covered drafting, factual synthesis, source review, tool
use and decisions to ask for missing information. Few experts consistently
ranked low. We chose a conservative REAP setting of 0.16, removed those
experts without merging them and renormalized the router over the survivors.

## Files and architecture

The BF16 Transformers checkpoint uses `Qwen3_5MoeForCausalLM`.
Use all 5 safetensors shards with `model.safetensors.index.json`,
`config.json`, the tokenizer and `chat_template.jinja`. The config records
Transformers 5.13.0.dev0. The index uses `model.language_model` keys
and separate expert weights. Check that your loader maps both correctly.

| Property | Value |
| --- | --- |
| Hidden size | 3072 |
| Layers | 48 |
| Routed experts | 216 per MoE layer |
| Original routed experts | 256 per MoE layer |
| Experts per token | 8 routed experts |
| Attention heads | 32 |
| Key/value heads | 2 |
| Head dimension | 256 |
| Vocabulary size | 248,320 |
| Indexed weight entries | 31,839 |
| Indexed tensor bytes | 207,972,470,784 |
| Estimated total parameters | about 104B |
| Contact | nick@proprietarylegal.com |

## Privacy Boundary

This public release intentionally excludes:

- client names;
- matter names;
- legal source item titles;
- private calibration prompts;
- attorney-client communications;
- privileged work product;
- local hostnames, private paths, credentials, or tokens.

The raw run configuration included machine-local paths and is not uploaded to
this repository. A public-safe settings summary is maintained in the PLI Labs
GitHub documentation.

## License

[Apache License 2.0](https://huggingface.co/Qwen/Qwen3.5-122B-A10B/blob/main/LICENSE)
applies. The upstream license is included in `LICENSE`. PLI Labs changed the
weights in all 5 safetensors shards, `model.safetensors.index.json` and
`config.json` as described above.

[Pruning settings](https://github.com/ProprietaryLegal/pli-labs/blob/main/research/qwen35-legal-reap/STACK_AND_SETTINGS.md) · [PLI Labs model card on GitHub](https://github.com/ProprietaryLegal/pli-labs/blob/main/reaps/Qwen3.5-104b-a10b-LegalReap/MODEL_CARD.md)

<!-- pli:footer:start -->

---

## About PLI Labs

“Your proprietary work product is your proprietary intelligence.” PLI Labs is the open research arm of Proprietary Legal Intelligence. We publish legal model prunes, serving recipes for owned hardware, and open-source tools so readers can inspect our methods and test our claims before hiring us.

Founded by a practicing trial lawyer, PLI builds AI systems around a legal organization's own work product: retrieval, staged workflows, validation, and attorney review. The approach grew from systems running on live matters in a litigation practice. Our consulting work supports deployment through approved frontier APIs, private cloud, or open-weight models on hardware you own. Explore the research or contact us about your organization's work.

[Website](https://proprietarylegal.ai) · [PLI Labs](https://proprietarylegal.ai/labs.html) · [Research](https://proprietarylegal.ai/research/index.html) · [GitHub](https://github.com/ProprietaryLegal) · [Hugging Face](https://huggingface.co/ProprietaryLegal) · [Contact](https://proprietarylegal.ai/contact.html)

Proprietary Legal Intelligence LLC is a technology consultancy, not a law firm, and does not provide legal services or legal advice.

<!-- pli:footer:end -->
