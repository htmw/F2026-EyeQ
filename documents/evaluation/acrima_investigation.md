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

## Checks still needed

- Verify the filename-based labels against the dataset source.
- Recalculate the baseline metrics from saved predictions.
