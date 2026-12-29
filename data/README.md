# Data dictionary

No image is included here. Image names are those of BRISC 2025, version 6 on Kaggle (`briscdataset/brisc2025`), and of the figshare brain tumor dataset. The tables are released under the MIT License of this repository, except where a source is named.

**Codes.** Classes: `glioma`, `meningioma`, `pituitary`, `no_tumor` (predicted class numbers: 0 = no tumor, 1 = glioma, 2 = meningioma, 3 = pituitary tumor). Relative of a test image (`stratum`, `test_relative_type`): `copy_plain` = plain copy, `copy_mirror` = mirror-image copy, `patient_only` = same-patient slice, `related` = near-duplicate, `unlinked` = no relative found. Halves: 1 and 2 = crossover halves, 0 = not in a half.

| File | Rows | Content |
|---|---|---|
| `brisc_overlap_groups.csv` | 6,000 images | `group`: group of related images (keep whole groups together in any split). `traced`, `figshare_patient`: source patient, if found. `test_linked`, `link_copy`, `link_patient`, `test_relative_type`: relatives of the test images in the official training set. `role_in_this_study`: `K` = clean training set, `C1` and `C2` = relatives in half 1 and half 2 (fixed halves), `val` = validation, `test` = test. `in_standard_training_set`, `in_clean_training_set`: training sets of this study |
| `brisc_per_image_7seeds.csv.gz` | 71 models × 1,000 test images | `arm`, `seed`: training set and seed (see the notebook for the names). `half`: fixed half. `pred`: predicted class. `p_true`: predicted probability of the true class. `dice`: Dice coefficient on tumor images (empty for no-tumor images). Models trained for one task only (`_cls`, `_effb0`, `_swint`: classification; `_seg`, `_unet`: segmentation) have no usable values for the other task. `pred_px`: number of pixels predicted as tumor |
| `brisc_per_image_redrawn.csv.gz` | 14 models × 1,000 test images | The same for the crossover models with redrawn halves; `XR1a_flip` = randomization 1, model *a*. `half` is still the fixed half; the half in each randomization is in `brisc_redrawn_halves.csv` |
| `brisc_redrawn_halves.csv` | 6,000 images | Half of every image in the fixed split (`half_v6`) and in the seven redrawn splits (`half_d1` to `half_d7`) |
| `brisc_redrawn_probabilities.npz` | 14 models × 1,000 test images × 4 classes | Class probabilities behind the calibration analysis |
| `brisc_hidden_mirror_copies.csv` | 30 test images | Test images whose mirrored training copy was found later by a search on whole images, with the correlation of the whole images and of the brain crops, and the training sets that hold the copy |
| `brisc_first_training_estimates.csv` | 42 contrasts | Frozen analysis of the first training (October 2026), as printed by `BRISC_round4_addendum.ipynb`: estimate, 95% interval, degrees of freedom, minimum detectable effect, p, and Holm-adjusted p or Benjamini–Hochberg q |
| `figshare_per_image.csv.gz` | 25 models × 449 test slices | `replicate`, `arm`, `seed`; `fig_file`, `fig_pid`: slice and patient; `group`: H0, H1 or H2 in that replicate; `correct`, `logp` (log-probability of the true class), `dice` |
| `figshare_set_sizes.csv` | 5 replicates | Number of test slices in H0 to H2, of their relatives, and of the training sets |
| `figshare_validation_history.csv` | 25 runs × 30 epochs | Macro-F1 (four output classes) and Dice on the validation patients |
| `published_audit_class_accuracy.csv` | 4 collections × 4 classes | Accuracy of one ResNet-50 classifier per collection before and after the removal of flagged test images. Source: `results/dedup_per_class_accuracy.csv` in https://github.com/nasir-uddin-66/Brain-Tumor-Leakage-Audit, commit 89c53eb, MIT License, Copyright (c) 2026 Ali Mohammad Nasir Uddin |
| `published_audit_brisc_flagged_images.csv` | 248 images | BRISC 2025 test images that the same audit flagged as true duplicates or adjacent slices. Source: `results/internal_leakage_final.csv` in the same repository |
