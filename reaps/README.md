# Legal REAPs

This directory explains PLI Labs' legal REAP work.

REAP is expert pruning for mixture-of-experts language models. The method
observes which routed experts activate on a calibration workload, ranks experts
by saliency, removes low-saliency experts, and saves a smaller checkpoint.

For legal use, the important question is not simply "how much smaller did the
model get?" The question is: what legal capability survived the cut?

## Why PLI Labs Works On Legal REAPs

Large open MoE models are often too big for small firms or local legal teams to
run comfortably. Legal REAPs are a way to ask whether a model can be reduced
around legal workloads instead of around coding workloads.

The intended benefits are:

- smaller local checkpoints;
- higher context or faster serving on owned hardware;
- easier follow-on finetuning;
- public, inspectable methods for legal-domain model compression.

## Current Public Case Studies

- [Qwen3.5-104b-a10b-LegalReap](Qwen3.5-104b-a10b-LegalReap/README.md)
  ([model card](Qwen3.5-104b-a10b-LegalReap/MODEL_CARD.md),
  [Hugging Face](https://huggingface.co/ProprietaryLegal/Qwen3.5-104b-a10b-LegalReap))
- [Qwen3.5-91b-a10b-LegalReap-Layerdrop6](Qwen3.5-91b-a10b-LegalReap-Layerdrop6/README.md)
  ([model card](Qwen3.5-91b-a10b-LegalReap-Layerdrop6/MODEL_CARD.md),
  [Hugging Face](https://huggingface.co/ProprietaryLegal/Qwen3.5-91b-a10b-LegalReap-Layerdrop6))
- [Qwen3.5 legal REAP research packet](../research/qwen35-legal-reap/README.md)
  and [campaign narrative](../wiki/qwen35-legal-reap-campaign.md)
- [MiniMax-M2.7 legal REAP 0.35](minimax-m2.7-legal-reap-0.35/README.md)
  ([model card](minimax-m2.7-legal-reap-0.35/MODEL_CARD.md),
  [Hugging Face](https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.35))
- [MiniMax-M2.7 legal REAP 0.45](minimax-m2.7-legal-reap-0.45/README.md)
  ([model card](minimax-m2.7-legal-reap-0.45/MODEL_CARD.md),
  [Hugging Face](https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.45))
- [MiniMax-M2.7 legal REAP 0.35 GGUF](https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.35-gguf)
- [MiniMax-M2.7 legal REAP 0.45 GGUF](https://huggingface.co/ProprietaryLegal/minimax-m2.7-legal-reap-0.45-gguf)
- [MiniMax-M2.7 REAP 172B-A10B Q4_K_M GGUF](https://huggingface.co/ProprietaryLegal/minimax-m2.7-reap-172b-a10b-q4-k-m-gguf)
- [MiniMax-M2.7 campaign narrative](../wiki/minimax-m2.7-legal-reap-campaign.md)

No legal benchmark scores are published for the MiniMax 0.35 and 0.45
checkpoints, their Q8_0 files or the Qwen3.5 checkpoints. These releases
are for supervised evaluation. The 172B GGUF links to a separate prune by
saricles quantized by exdysa.

### Adaptive MiniMax releases

- [MiniMax-M2.7 adaptive BASE](https://huggingface.co/ProprietaryLegal/MiniMax-2.7-LegalReapV2Adaptive-BASE) includes BF16 weights and a padded Q8_0 export. The recovery run produced no public release.
- [MiniMax-M3 0.22](https://huggingface.co/ProprietaryLegal/minimax-m3-legal-reap-0.22) is a text-only prune under review.
- [MiniMax-M3 0.25](https://huggingface.co/ProprietaryLegal/minimax-m3-legal-reap-0.25) is a text-only prune under review.

Neither published M3 checkpoint was repaired by further training. The
held-out divergence and faithfulness checks were never completed. The BF16
adaptive releases require a loader that honors the counts for each layer.

## Legal REAP Checklist

Every future validated legal REAP should ship with:

- base model identity and license notes;
- calibration workload summary;
- prune ratio and remaining-expert count;
- model-size and serving notes;
- privacy-safe evaluation set description;
- validation status for calibration, observe diagnostics, and legal eval checks;
- known limitations;
- links to the PLI website.

## Links

- https://proprietarylegal.com
- https://proprietarylegal.ai
