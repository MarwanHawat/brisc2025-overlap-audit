# BRISC 2025 train–test overlap audit

Code and results for the article:

> Alhawat, M.; Al Hassan, A.; Mouhamadou, M.; Esper, P.; Habib, M.; Hage-Diab, A.; Kanaan, M.; Diab, A. *Do Brain Tumor MRI Benchmark Scores and Saliency Maps Measure What They Claim? A Randomized Crossover Audit of BRISC 2025.* Manuscript for *Bioengineering* (MDPI), 2026.

The study searches every official BRISC 2025 test image for relatives in the training set (plain copies, mirror-image copies, near-duplicates and slices of the same patient), measures with a randomized crossover how much training on these relatives raises classification, segmentation and calibration scores, and tests four saliency methods. No MRI image is redistributed here.

## Contents

| Path | What it is |
|---|---|
| `notebooks/BRISC_contamination_controlled_multitask_v6.ipynb` | The single analysis notebook, saved with its outputs (December 2026 campaign). It downloads the public datasets, audits the split, builds the groups of related images, trains every model (three seeds), and computes every number, table and figure of the article's primary analysis. Cell 40 is an exploratory external test on BraTS 2020 that is **not** reported in the article, because BraTS slices are skull-stripped and co-registered and BRISC slices are not (see Section 4.4 of the article). |
| `notebooks/BRISC_v7_addon_on_top_of_v6.ipynb` | Add-on notebook (extension fixed 7 December 2026), saved with its outputs. It runs the v6 cells it needs from the v6 file, unchanged (SHA-256 checked), and reuses v6's stored runs. It trains four more seeds (11, 42, 101, 2027) for the five configurations behind the primary endpoints, runs cascading weight randomization and two more tumor-removal methods, and recomputes the frozen analysis with 3 seeds (identical to v6), 7 seeds, the 4 new seeds alone and their last-epoch predictions. |
| `notebooks/BRISC_collect_for_manuscript.ipynb` | Collects the result files of a finished run into one zip. |
| `notebooks/archive_october_2026/` | The October 2026 campaign (main notebook v3 and its round-4 addendum), kept for Table A6 of the article. Superseded by v6 and v7. |
| `results/round4/per_image_all_runs.csv.gz` | Per-image predictions (class, probability of the true class, Dice) of every trained model and seed on the 1,000 official test images. |
| `results/round4/*.csv` | Corrected statistics behind Tables 5–7 and A1–A6 and Figures 4 and 6. |
| `results/round5/*.csv` | Calibration (R1) and the reconciliation with the audit of Uddin and Ferdouse (R2). |
| `results/round7/` | Outputs of the v7 add-on: `brisc_round7/` (status, reproducibility check, cascading randomization, tumor-removal methods, J2 seed and J3 epoch tables, figures) and one folder per analysis (`_3seeds`, `_7seeds`, `_new4`, `_new4_last`). Note: the v6 A- and R-cells, if re-run now, include the extra seeds; the frozen 3-seed results are `brisc_round7_3seeds`. |

Every number in the article can be recomputed from `per_image_all_runs.csv.gz` with the statistics cells of the notebook, without retraining.

## Notes on the saved checks

`results/round4/A9_summary.json` lists three checks marked `false` ("A1 primary CI bounds within 0.005 of the manuscript", "A3 Table 3 values reproduced", "A4 ... reproduced"). These checks compare the December estimates with the values of the October campaign that the round-4 code was first written against; they are expected to fail after retraining and do not indicate an error. Table A6 of the article reports both campaigns side by side. `results/round4/crossover_per_half_and_control.csv` holds the per-half crossover estimates and the class-wise negative control reported in Section 3.3.

## Reproducibility note

Models were trained twice with the same code and seeds (October and December 2026, with PyTorch 2.11.0 and 2.14.1). The two campaigns give slightly different estimates; the article reports the December campaign and compares both in Table A6. On 7 December 2026 the v7 notebook retrained one December run (clean model, seed 1337) in a new session on the same GPU type and reproduced its stored predictions exactly (`results/round7/brisc_round7/J1_repro_check.json`). The repeat runs used for the explanation tests were trained with channels-last memory layout and cuDNN autotuning, which are not deterministic, and differ slightly from the main runs.

## Data sources

- BRISC 2025, Kaggle `briscdataset/brisc2025`: https://doi.org/10.34740/KAGGLE/DS/7632487
- Figshare brain tumor dataset: https://doi.org/10.6084/m9.figshare.1512427

## Environment

Google Colab with one NVIDIA Tesla T4 GPU; Python 3.13.16, PyTorch 2.14.1 (CUDA 13.0), NumPy 2.4.6, pandas 2.2.3, SciPy 1.16.3, scikit-learn 1.6.1, OpenCV 4.14.0.

## Licence

MIT (see `LICENSE`).

## Contact

Corresponding author: Ahmad Diab (ahmad.diab@liu.edu.lb), Lebanese International University. Code questions: Marwan Alhawat (51630914@students.liu.edu.lb).
