# BRISC 2025 train–test overlap audit

Code, per-image predictions and groups of related images for the article:

> Alhawat, M.; Al Hassan, A.; Mouhamadou, M.; Esper, P.; Habib, M.; Hage-Diab, A.; Kanaan, M.; Diab, A. *Removing Leaked Test Images Can Miss the Effect of Data Leakage: Five Audits Compared on Brain Tumor MRI.* Manuscript prepared for *Bioengineering* (MDPI), 2026.

Of the 1,000 official BRISC 2025 test images, 802 have a relative in the training set: a copy, a mirror-image copy, a near-duplicate or another slice of the same patient. The study applies five audits of this leakage to the same trained networks and checks three of them on models that saw no relatives. It repeats the comparison on the figshare dataset, where exposure to other slices of a test patient was assigned at random. No MRI collection is redistributed here.

## What the repository is for

1. **Overlap-free splits of BRISC 2025.** `data/brisc_overlap_groups.csv` assigns each of the 6,000 images to one of 1,835 groups of related images and names the figshare patient of 4,028 of them. Keep whole groups together when you split.
2. **All statistics without a GPU.** `notebooks/BRISC_reanalysis_five_audits.ipynb` recomputes the audits, tables and figures from the stored predictions in a few minutes.
3. **The full study.** The training notebooks download the public datasets, search for related images, train every model and store its predictions.

## Notebooks

| Notebook | What it does |
|---|---|
| `BRISC_reanalysis_five_audits.ipynb` | Statistics, tables and figures of the article from the files in `data/`. No training. Start here. |
| `training/BRISC_contamination_controlled_multitask_v6.ipynb` | Main notebook: data audit, groups of related images, training of the BRISC models with three seeds (second training, November and December 2026), and the frozen analysis. |
| `training/BRISC_v7_addon_on_top_of_v6.ipynb` | Four more seeds, and the check of the epoch selection. |
| `training/BRISC_v9_addon_on_top_of_v6.ipynb` | Crossover with redrawn halves (this includes version 8), and the figshare study. |
| `first_training_october/BRISC_contamination_controlled_multitask_v3.ipynb`, `first_training_october/BRISC_round4_addendum.ipynb` | First training of October 2026, saved with its outputs. Its models and predictions were lost. The article gives its estimates in Table A2 only. |

The training notebooks run on Google Colab with a GPU and Google Drive, in the order v6, v7, v9. They were saved with their outputs. Some checks in v6, v7 and v9 are marked `[FAIL]`. They compare the second training with stored values of the first training or of an earlier draft, ask whether a repeated run is identical to the original, or count contrasts that do not exist for the added seeds. They do not point to an error in the analysis. The notebooks also hold analyses for other questions (network design, saliency maps, images from another source), which are not part of the article.

## Quick start

```bash
git clone https://github.com/MarwanHawat/brisc2025-overlap-audit.git
cd brisc2025-overlap-audit
pip install -r requirements.txt
jupyter notebook notebooks/BRISC_reanalysis_five_audits.ipynb
```

An overlap-free split in Python:

```python
import pandas as pd
from sklearn.model_selection import GroupShuffleSplit   # pip install scikit-learn

images = pd.read_csv("data/brisc_overlap_groups.csv")
split = GroupShuffleSplit(n_splits=1, test_size=0.2, random_state=0)
train, test = next(split.split(images, groups=images["group"]))
```

## Folders

```
data/                      per-image predictions, groups of related images, small tables
figures/                   figures of the article and the example images behind Figure 2
notebooks/                 re-analysis notebook (start here)
  training/                notebooks that trained the models of the article
  first_training_october/  notebooks of the first training
results_frozen_analysis/   tables written by the training notebooks
results_reanalysis/        tables written by the re-analysis notebook
```

## Data files

`data/` holds the per-image predictions of all 110 models of the study, the groups of related images, the randomized halves and a few small tables. `data/README.md` explains every file and column. `results_frozen_analysis/` holds the tables written by v7 and v9, and `results_reanalysis/` those written by the re-analysis notebook, which recomputes the former and stops if any value differs.

## Data sources

- BRISC 2025, Kaggle `briscdataset/brisc2025`: https://doi.org/10.34740/KAGGLE/DS/7632487; data descriptor: https://doi.org/10.1038/s41597-026-06753-y (CC BY 4.0). The ten example images in `figures/crops/` come from this dataset.
- figshare brain tumor dataset: https://doi.org/10.6084/m9.figshare.1512427 (CC BY 4.0).
- Published audit used in Section 3.7: A. M. Nasir Uddin, https://github.com/nasir-uddin-66/Brain-Tumor-Leakage-Audit (MIT License, Copyright (c) 2026 Ali Mohammad Nasir Uddin), commit 89c53eb; article: https://doi.org/10.1007/s10278-026-02489-8.

## Environment

- Training: Google Colab, one NVIDIA Tesla T4 GPU, Python 3.13.16, PyTorch 2.14.1 (CUDA 13.0). The first training of October 2026 used PyTorch 2.11.0.
- Re-analysis: any recent Python with the packages in `requirements.txt`; no GPU.

Training is not fully reproducible. Of 17 BRISC runs repeated with the same seed, four gave identical predictions; in the other 13, the predicted class agreed for 94.0% to 99.4% of the test images. The re-analysis starts from the stored predictions and gives the same numbers on every run.

## License

MIT (see `LICENSE`). The example images in `figures/crops/` belong to BRISC 2025 (CC BY 4.0), and the two `published_audit_*` tables come from the repository of A. M. Nasir Uddin (MIT License).

## How to cite

Please cite the article above.

## Contact

Ahmad Diab (ahmad.diab@liu.edu.lb), School of Engineering, Lebanese International University, Beirut, Lebanon.
