# ACRIMA performance investigation

## Purpose

Investigate the low glaucoma performance on ACRIMA.
The approved model and frozen settings remain unchanged.

## Saved baseline

Source: `results/external/frozen_run_20261030/metrics.csv`

Model: shared model, seed 42.
Decision policy: `final_referral`, including "Uncertain, refer".

- Images: 705
- Glaucoma: 396
- Non-glaucoma: 309
- AUROC: 0.5098
- AUROC 95% confidence interval: 0.4666–0.5540
- Sensitivity: 14.65%
- Specificity: 83.17%
- Referral rate: 15.60%
- Glaucoma cases referred: 58 of 396
- Glaucoma cases not referred: 338 of 396

These are the previously saved results, not a new evaluation run.

## Checks still needed

- Verify the filename-based labels against the dataset source.
- Verify preprocessing and image paths.
- Recalculate the baseline metrics from saved predictions.
