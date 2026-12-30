# MiniMax-M2.7 Legal REAP Campaign

PLI Labs used legal work to choose which MiniMax-M2.7 experts to keep.
No legal benchmark scores are published for the 0.35 and 0.45 checkpoints
or their Q8_0 files. They are research releases for supervised evaluation.

## Why This Campaign Matters

Most public model pruning work is optimized around coding, general chat, or
generic benchmark performance. That is useful, but it is not the same thing as
legal work.

Legal drafting and review stress different capabilities:

- long-form factual synthesis;
- formal legal prose;
- careful distinction between facts, inferences, and advocacy;
- source-grounded summarization;
- retrieval-sensitive reasoning;
- conservative refusal behavior;
- lawyer-reviewable intermediate outputs.

A coding-focused prune can look efficient while removing the exact capabilities
a lawyer needs. PLI's legal REAP thesis is that the calibration workload should
match the legal behavior the model is supposed to preserve.

## What Was Built

The MiniMax-M2.7 campaign used a legal-orchestrator calibration direction rather
than a coding benchmark. Public-safe run facts:

- Base family: MiniMax-M2.7.
- Working precision: bf16 after FP8-to-bf16 pre-dequantization for V100-class
  hardware compatibility.
- Architecture profile: 62 layers, 256 routed experts per layer, top-8 routing.
- Calibration shape: legal drafting rows plus harness-style agentic and refusal
  behavior rows.
- 0.35 prune: 89 experts pruned per prunable layer, 167 experts remaining.
- 0.45 prune: 115 experts pruned per prunable layer,
  141 experts remaining.

The 0.35 artifact was structurally verified with 61 safetensors shards, an index
file, no missing indexed shard keys, and configuration showing 167 local experts.

The 0.45 index accounts for all 52 shards and the configuration records
141 experts per layer. A complete file set does not establish source
accuracy, refusal behavior or legal reasoning.

## Release notes

The BF16 weights of both prunes are no longer published. Their Q8_0 files remain:
[0.35](https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.35-gguf) and
[0.45](https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.45-gguf).

- [MiniMax-M2.7 legal REAP 0.35](../reaps/minimax-m2.7-legal-reap-0.35/README.md)
- [MiniMax-M2.7 legal REAP 0.45](../reaps/minimax-m2.7-legal-reap-0.45/README.md)

## Links

- https://proprietarylegal.ai
- https://proprietarylegal.com
