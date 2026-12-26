# MiniMax-M2.7 Legal REAP 0.45

PLI Labs pruned MiniMax-M2.7 for local experiments in legal drafting, source
review and abstention. No legal benchmark scores are published for the BF16
checkpoint or its Q8_0 release. Evaluate each file on the work you intend
to do under a lawyer’s supervision.

[Model card](MODEL_CARD.md) · [BF16 checkpoint](https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.45) · [Q8_0 GGUF](https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.45-gguf)

## How The 0.45 Run Was Created

Known public-safe run facts:

- Base family: MiniMax-M2.7.
- Working precision: bf16 after FP8-to-bf16 pre-dequantization for V100-class
  hardware compatibility.
- Model structure used by the profile: 62 layers, 256 routed experts per layer,
  top-8 expert routing.
- Prune ratio: 0.45.
- Expert cut: 115 experts pruned per prunable layer.
- Remaining experts: 141 per prunable layer.
- Calibration shape: the same legal-orchestrator direction used in the MiniMax
  campaign, designed around legal drafting plus harness-style behavior.
- The index accounts for all 52 safetensors shards. It verifies the file
  layout only. Legal accuracy after pruning is unknown.

## Links

- PLI Labs website: https://proprietarylegal.com
- Research site: https://proprietarylegal.ai
