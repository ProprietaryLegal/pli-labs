# Model Card: MiniMax-M2.7 Legal REAP 0.45

PLI Labs pruned MiniMax-M2.7 to 141 routed experts per layer for local
evaluation of drafting, source review and refusal on incomplete records.
No legal benchmark scores are published for this checkpoint or its GGUF.
A lawyer must verify the facts and citations in any draft.

**Built with MiniMax M2.7.** The [MiniMax Non-Commercial License](https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.45/blob/main/LICENSE)
requires prior written permission and attribution for commercial use.

## Model Details

| Field | Value |
| --- | --- |
| Model family | MiniMax-M2.7 |
| Release name | MiniMax-M2.7 Legal REAP 0.45 |
| Release status | Research checkpoint |
| Publisher | PLI Labs / Proprietary Legal Intelligence |
| Pruning method | REAP-style routed-expert pruning |
| Base architecture profile | 62 layers, 256 routed experts per layer, top-8 routing |
| Working precision | bf16 after FP8-to-bf16 pre-dequantization for V100-class compatibility |
| Prune ratio | 0.45 |
| Expert cut | 115 experts pruned per prunable layer |
| Remaining experts | 141 experts per prunable layer |
| Public weights | Distributed through Hugging Face |
| Public docs | `README.md`, this model card, and the MiniMax-M2.7 campaign narrative |
| Contact | nick@proprietarylegal.com |

## Intended Use

This candidate is intended for research and evaluation of aggressive
legal-domain model compression. The target workflows are:

- legal drafting and revision assistance under lawyer supervision;
- long-form legal and factual synthesis;
- source-grounded summarization;
- retrieval-sensitive analysis;
- conservative refusal behavior when the record is incomplete;
- workflow-oriented agent behavior in legal automation harnesses;
- local serving experiments where a smaller checkpoint may materially improve
  fit, context, or throughput.

The intended deployment pattern is local or on-premises evaluation on hardware
controlled by the lawyer, firm, or legal organization.

## Out-of-Scope Use

This candidate should not be used for:

- unsupervised legal advice;
- final court filings without attorney review;
- citation generation without independent source verification;
- client-specific work where the user cannot verify source support;
- production deployment based only on this card;
- claims that aggressive pruning is safe for all legal tasks;
- non-legal capability claims such as coding superiority or general chat
  quality.

## Calibration Signal

The calibration shape followed the same legal-orchestrator direction used in
the MiniMax-M2.7 campaign. It was designed around legal drafting plus
harness-style behavior, with the goal of preserving legal prose, factual
synthesis, source fidelity, refusal behavior, and workflow-sensitive reasoning.

The public repository does not include private prompts, client matter details,
privileged work product, private file paths, or raw client-source examples.

## Pruning Procedure

The run used REAP-style routed-expert pruning:

1. Convert or prepare MiniMax-M2.7 weights for the target working precision.
2. Run the legal calibration workload through the observer.
3. Rank routed experts by observed saliency for the legal workload.
4. Remove low-saliency experts according to the 0.45 prune ratio.
5. Save 141 experts per layer. The index accounts for all 52 safetensors shards.

## Hardware and Serving Notes

The candidate was designed for local owned-hardware evaluation. Deployment
should be validated on the intended runtime, quantization path, context tier,
and legal workflow before any production use.

PLI Labs' public owned-hardware research is relevant background. The public
research pages summarize broad serving lessons without exposing private launch
recipes, internal topology, hostnames, ports, or local file paths:

- `../../research/v100/README.md`
- `../../research/b70/README.md`

## Limitations

The index verifies file structure only. Test source fidelity, refusal, tool
selection and reasoning across long records. Verify citations, keep an audit
record and escalate when the evidence is incomplete.

## Privacy Boundary

This public card intentionally excludes:

- client names;
- closed-client materials;
- attorney-client communications;
- privileged work product;
- private hostnames or file paths;
- raw prompts copied from live matters;
- secrets, credentials, or tokens.

## Version and Provenance

| Item | Value |
| --- | --- |
| Original card version | 1.0 |
| Original card date | 2026-06-18 |
| Public status | Research checkpoint |
| Related README | `README.md` |
| Campaign narrative | `../../wiki/minimax-m2.7-legal-reap-campaign.md` |
| Release principles | `../../wiki/release-principles.md` |
| Hugging Face checkpoint | `https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.45` |
| Hugging Face GGUF | `https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.45-gguf` |

## Citation

If discussing this candidate, cite it as:

> PLI Labs. MiniMax-M2.7 Legal REAP 0.45 model card. Proprietary Legal
> Intelligence, 2026.

## Links

- https://proprietarylegal.com
- https://proprietarylegal.ai
- https://github.com/ProprietaryLegal/pli-labs
- https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.45
- https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.45-gguf
