# Training status (Ryan)

Last updated: 2026-12-04, about 18:40.

## Run 1 — Clean FT (#5): done

- Checkpoint: `baseline2_clean.pth` (1.0 GB, weights only). Too large for GitHub; it goes in the shared Drive folder.
- Best val WER: **4.44%** at step 2500 (300 clips from s3/s4, beam 5, decoder 0.9 / CTC 0.1).
- Val WER by step 500 / 1000 / 1500 / 2000 / 2500: 5.83 / 5.17 / 4.78 / 4.83 / 4.44.
- 2,500 steps, 52.9 min, 0.76 s/step, 4.04 GiB peak.
- Logs: `runs/baseline2_clean/` (`hparams.json`, `curve.csv`, `best.json`).
- Evaluate with `sh src/eval_all.sh b2 checkpoints/baseline2_clean.pth`.

## Run 2 — Aug FT (#6): training

- Same settings as run 1, with `--corrupt-p 0.5 --corrupt-rng`. Expected to finish around 19:15.
- `--corrupt-rng`: without it, `random_corrupt` uses a fixed seed, so every clip gets the same occlusion box and the same dropped frames. Run 3 will use the same flag.
- Step-100 check: 34% WER on 50 val clips (run 1 had 31% at the same point).
- The checkpoint will be named `aug_corrupt.pth`.

## Run 3 — Ours, consistency (#14): after run 2

- Expected to finish around 20:30.
- Review of the `--consistency-weight` code found two problems in the clean-view pass, fixed locally and not yet pushed:
  1. BatchNorm running statistics were updated a second time per batch on all-clean data, which would confound Aug FT vs Ours.
  2. Dropout was on, so the target was a noisy sample.
  The target pass now runs with dropout off and restores the BatchNorm buffers afterwards.
- The fix will be smoke-tested on the GPU after run 2 and pushed before run 3 starts.
- The weight will be chosen from the 20-step timing run (weight × cons at 10–30% of the total loss) and posted here.

## Settings shared by all three runs

AdamW, lr 1e-4, weight decay 0.03, betas (0.9, 0.98), gradient clip 10, 200 warmup steps then cosine decay to 1e-6, bf16.
Batch 8 × 4 accumulation = 32 clips per step, 2,500 steps.
Trainable: front-end, 512→768 projection, top 3 Conformer blocks, final encoder LayerNorm (54.2M of 250.4M parameters). Decoder and CTC head frozen.
Augmentation: random 88×88 crop, horizontal flip p=0.5, time masking.
Validation: 300 clips (150 each from s3 and s4) every 500 steps; best checkpoint kept.
Training data: 2,997 GRID clips (111 per training speaker), cropped with `src/preprocess.py`.

## Notes

- The laptop GPU sometimes drops to about half speed for a few minutes, so runs take 50–55 minutes.
- Open question: run 1's val WER was still edging down at the end (4.78 → 4.44). Keep 2,500 steps for all three, or add a longer clean run afterwards as a separate extra?
