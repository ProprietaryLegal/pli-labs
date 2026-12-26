---
license: other
license_name: minimax-non-commercial
license_link: https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.45/blob/main/LICENSE
library_name: transformers
pipeline_tag: text-generation
language:
- en
tags:
- minimax
- minimax-m2.7
- legal-ai
- legal-reasoning
- mixture-of-experts
- reap
- expert-pruning
- text-generation
base_model: MiniMaxAI/MiniMax-M2.7
base_model_relation: finetune
---

# MiniMax-M2.7 Legal REAP 0.45

<!-- pli:blurb:start -->

> Published by [PLI Labs](https://proprietarylegal.ai/labs.html), the open research arm of [Proprietary Legal Intelligence](https://proprietarylegal.ai). PLI builds AI systems around a legal organization's own work product, combining retrieval, staged workflows, validation, and attorney review. Visit [proprietarylegal.ai](https://proprietarylegal.ai) to explore our work and discuss what your organization needs.

<!-- pli:blurb:end -->

This BF16 checkpoint is a pruned version of [MiniMax-M2.7](https://huggingface.co/MiniMaxAI/MiniMax-M2.7) for legal teams testing local drafting and review.
PLI Labs removed 115 of the 256 routed experts in each of the 62 layers, leaving 141 per layer.
Each token still uses eight experts per layer.

**No legal benchmark scores are published for this checkpoint.** Its accuracy
after pruning is unknown. Use it for supervised evaluation only.

## How we chose the experts

We converted the FP8 weights to BF16 and used router-weighted expert
activation pruning (REAP). We ranked experts by their activity during legal
drafting, factual synthesis, workflow decisions and refusals.
We removed the lowest-ranked experts in each layer.

| Field | Value |
| --- | --- |
| Model family | MiniMax-M2.7 |
| Publisher | PLI Labs / Proprietary Legal Intelligence |
| Release status | Research checkpoint |
| Format | Transformers/safetensors checkpoint |
| Pruning method | REAP-style routed-expert pruning |
| Working precision | bf16 |
| Intended domain | Lawyer-supervised legal drafting, review, and analysis |
| Base model | MiniMaxAI/MiniMax-M2.7 |
| Contact | nick@proprietarylegal.com |

## What to check

The Transformers checkpoint has 52 safetensors shards, `model.safetensors.index.json`,
`config.json`, the tokenizer and `chat_template.jinja`. Use the full set.

Test long documents, revisions and summaries against their sources. Check
whether the model distinguishes facts from inferences and flags missing evidence. A lawyer must verify
every fact and citation before relying on a draft or filing it. Do not use
the model for unsupervised advice or work you cannot check independently.

[Pruning notes on GitHub](https://github.com/ProprietaryLegal/pli-labs/blob/main/reaps/minimax-m2.7-legal-reap-0.45/MODEL_CARD.md)

## Privacy Boundary

This release does not include client files, closed-client materials,
attorney-client communications, privileged work product, private prompts,
internal host details, local file paths, credentials, or tokens.

## License

**Built with MiniMax M2.7.** Keep the copyright and permission notices in the
[MiniMax Non-Commercial License](https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.45/blob/main/LICENSE) with copies.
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
