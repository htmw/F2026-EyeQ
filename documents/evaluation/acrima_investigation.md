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

## Local label and path check

Checked on 27 November 2026 without regenerating labels or running the model.

- All 705 rows in `labels/external/acrima_labels.csv` have unique paths.
- Every path points to an existing original image, and its filename matches the CSV.
- Every saved label matches the current script's rule: filenames containing
  `_g_` receive label 1; other filenames receive label 0.
- Images Im001 through Im309 have label 0 (309 images). Images Im310 through
  Im705 have label 1 (396 images).
- Every row has `split=test`.

No accompanying label file or README was found under `data/External/ACRIMA`.
No archive with ACRIMA in its filename was found under repository `data/`
or directly in the local Downloads folder.

These checks establish that the CSV agrees with the local filenames and that
the original image paths resolve. They do not independently confirm the
authors' meaning of `_g_`. Source confirmation remains open; this is not
evidence that the labels are wrong. No labels were changed.

## Preprocessing and saved-run check

Checked on 27 November 2026 using the local Python environment (OpenCV 4.14.0).

- All 705 processed images resolve under `Preprocessed/ACRIMA/Images/`
  using the same path mapping as `scripts/evaluate_external.py`.
- All 705 decode as 512 x 512, three-channel images.
- The SHA-256 hash of every processed image matches its recorded hash in
  `results/external/frozen_run_20261030/run_manifest.json`.
- The ACRIMA label CSV also matches its recorded SHA-256 hash.
- For every original image, the existing `crop_fundus` function from
  `scripts/preprocess_images.py` was applied, followed by a 512 x 512 resize
  with `cv2.INTER_AREA` and default JPEG encoding. All 705 recreated files
  matched the existing processed files byte for byte. Recreation was done
  in memory; no image files were overwritten.

This confirms that the current local inputs match the recorded evaluation
inputs and that the current preprocessing reproduces them. It does not prove
that this crop is the best choice for ACRIMA or preserves every clinically
relevant feature. Assessing that is part of the performance investigation.
No model inference was rerun, and no frozen settings were changed.

## Baseline recalculated from saved predictions

Checked on 27 November 2026. No model was run; only saved outputs were read.

Input: `results/external/frozen_run_20261030/predictions.csv`, filtered to
`dataset=ACRIMA`, `model_kind=shared`, `seed=42` and `disease=glaucoma`.

- The filter returns 705 rows with 705 unique paths.
- The `label` column in these rows matches `labels/external/acrima_labels.csv`
  for every path (0 mismatches): 396 positives and 309 negatives.

Method:

- AUROC was computed directly as the Mann-Whitney statistic: over all
  396 x 309 glaucoma and non-glaucoma pairs, the share of pairs in which the
  glaucoma image has the higher score, counting ties as one half.
- AUROC was computed twice, from the `probability` column (calibrated) and
  from the `raw_logit` column. Both give 0.5098. This is expected: Platt
  scaling with a positive slope keeps the order of the scores, so it cannot
  change AUROC.
- An image counts as referred when its `decision` is `Refer` or
  `Uncertain, refer`, which is the `final_referral` policy. Sensitivity is
  TP / 396, specificity is TN / 309 and the referral rate is
  (TP + FP) / 705.

| Metric | Recalculated | Saved in `metrics.csv` |
|---|---|---|
| AUROC | 0.5098 | 0.5098 |
| True positives (referred glaucoma) | 58 | 58 |
| False positives (referred non-glaucoma) | 52 | 52 |
| True negatives | 257 | 257 |
| False negatives (missed glaucoma) | 338 | 338 |
| Sensitivity | 14.65% | 14.65% |
| Specificity | 83.17% | 83.17% |
| Referral rate | 15.60% | 15.60% |

Decision counts: 65 `Refer`, 45 `Uncertain, refer` and 595 `No concern`.
The frozen glaucoma threshold for this model is about 0.0147 and the
uncertainty margin is about 0.0012.

All recalculated values match the saved metrics. The bootstrap confidence
interval was not recalculated. This check confirms the arithmetic of the saved
results. It does not explain why performance on ACRIMA is low.

## Dataset source

ACRIMA was released with: A. Diaz-Pinto, S. Morales, V. Naranjo, T. Köhler,
J. M. Mossi and A. Navea, "CNNs for automatic glaucoma assessment using fundus
images: an extensive validation," *BioMedical Engineering OnLine*, vol. 18,
art. 29, 2019. DOI: 10.1186/s12938-019-0649-y. Open-access copy:
https://pmc.ncbi.nlm.nih.gov/articles/PMC6425593/ (ref12 in the technical paper).

What the paper states:

- The database has 705 fundus images: 396 glaucomatous and 309 normal.
- All images were annotated by two glaucoma experts.
- The released images are cropped around the optic disc.
- The data are linked from https://figshare.com/s/c2d31f850af14c5b5232.
- The authors note that public glaucoma datasets use different labeling
  criteria, for example whether experts used the patient's clinical history
  or only the image.
- With their own model and preprocessing, testing on ACRIMA only gave an AUC
  of 0.7678. This is context, not a directly comparable result.

Comparison with the local files:

- **Verified:** the local counts match the paper. The 396 filenames containing
  `_g_` (Im310 to Im705) match the 396 glaucomatous images, and the 309 other
  filenames (Im001 to Im309) match the 309 normal images.
- **Not confirmed:** the paper does not describe the `_g_` filename convention
  or provide a per-image label list. Matching totals are consistent with the
  convention but do not show that each image has the authors' label. The
  figshare page could not be read during this check.

## Checks still needed

- Confirm the meaning of `_g_` from the authors' dataset page or the files
  released with the dataset.
