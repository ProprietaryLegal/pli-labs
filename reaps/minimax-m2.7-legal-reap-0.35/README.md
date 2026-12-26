# MiniMax-M2.7 Legal REAP 0.35

PLI Labs pruned MiniMax-M2.7 for local experiments in legal drafting, source
review and abstention. No legal benchmark scores are published for the BF16
checkpoint or its Q8_0 release. Evaluate each file on the work you intend
to do under a lawyer’s supervision.

[Model card](MODEL_CARD.md) · [BF16 checkpoint](https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.35) · [Q8_0 GGUF](https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.35-gguf)

## How The 0.35 Run Was Created

Known public-safe run facts:

- Base family: MiniMax-M2.7.
- Working precision: bf16 after FP8-to-bf16 pre-dequantization for V100-class
  hardware compatibility.
- Model structure used by the profile: 62 layers, 256 routed experts per layer,
  top-8 expert routing.
- Prune ratio: 0.35.
- Expert cut: 89 experts pruned per prunable layer.
- Remaining experts: 167 per prunable layer.
- Calibration shape: a legal-orchestrator composite with legal drafting and
  harness-style rows.
- Observed token count after the token-count fix: 1,310,184 non-padding tokens
  over 640 batches.
- The saved 0.35 artifact was verified structurally: 61 safetensors shards,
  index present, no missing indexed shard keys, and config showing 167 local
  experts.

## What It Proved

The 0.35 run proved useful engineering facts:

- FP8 source weights could be converted for V100-class hardware.
- A legal composite calibration set could drive a full observe/prune flow.
- REAP observations can be reused for multiple ratios.
- Structural pruning under CPU offload needed a safer live-state save path.
- Public release materials need validation evidence, not just successful model
  saving.

## Links

- PLI Labs website: https://proprietarylegal.com
- Research site: https://proprietarylegal.ai
