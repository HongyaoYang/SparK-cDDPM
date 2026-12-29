# SparK-cDDPM Anomaly Detection

**First-place project, Summer Undergraduate Research Fellowship (SURF)**  
Academy of Life and Natural Sciences, Xi'an Jiaotong-Liverpool University.

[![Award: SURF First Place](https://img.shields.io/badge/Award-SURF%20First%20Place-956413?style=flat-square)](#award-and-recognition) [![Model: Diffusion](https://img.shields.io/badge/Model-Diffusion-08776F?style=flat-square)](source/) [![Evaluation: 5 folds](https://img.shields.io/badge/Evaluation-5%20folds-525968?style=flat-square)](#recorded-benchmark-results)

A diffusion model trained on healthy IXI scans reconstructs T2 brain MRI. Differences between the input and reconstruction highlight possible anomalies. On 369 BraTS 2020 cases, the recorded ensemble achieved **0.595 patient-macro AUPRC** and **0.867 patient-macro AUROC**.

[Results](#recorded-benchmark-results) · [Prediction examples](#qualitative-predictions) · [Data](#data-sources-and-unified-preprocessing) · [Source](source/)

![SparK-cDDPM workflow](figures/spark_cddpm_workflow.svg)

## Recorded benchmark results

The figures show the **cDDPM-SparK five-fold ensemble, seed 2026**, evaluated on 369 BraTS2020 patients in the SURF benchmark. Scores are threshold-free pixel-level measures within the evaluation mask. Macro metrics average patient-level scores; pooled metrics aggregate pixels across patients. They answer different questions and are not interchangeable.

![Macro and pooled benchmark metrics](figures/poster_01_key_metrics.png)

![Pooled precision-recall and ROC curves](figures/poster_02_pr_roc_curves.png)

![Patient-level performance distribution](figures/poster_03_patient_distribution.png)

Pooled AUPRC was **0.471** and pooled AUROC was **0.857**. The historical figures use recorded metrics, not a new run. No threshold-tuned Dice or clinical validation is claimed.

## Qualitative predictions

![Three BraTS T2 examples showing inputs, reconstructions, anomaly maps and tumour reference contours](figures/poster_04_qualitative_cases.png)

The three cases were selected at the 20th, 50th and 80th percentiles of patient-level residual AUPRC, respectively, to show a range of performance. Each row shows a T2 input slice, its reconstruction, the residual and native anomaly maps, and the tumour reference contour. Red contours are ground-truth annotations shown for visualisation after evaluation, not model predictions. Brighter map values indicate larger anomaly scores; they are not thresholded segmentation masks. The displayed AUPRC is patient-level, not a score calculated solely on the pictured slice.

## Data sources and unified preprocessing

- **IXI T2 (healthy reference scans):** [IXI — Information eXtraction from Images](https://brain-development.org/ixi-dataset/), an EPSRC-funded project (GR/S21533/02), with T2 downloads hosted by Imperial College London. Scans were acquired at Hammersmith Hospital, Guy’s Hospital and the Institute of Psychiatry in London. The source dataset is distributed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
- **BraTS 2020 T2 (glioma scans and tumour annotations):** [MICCAI BraTS 2020 — official data page](https://www.med.upenn.edu/cbica/brats2020/data.html), hosted by the Center for Biomedical Image Computing and Analytics (CBICA) at the University of Pennsylvania. The scans and annotations come from multiple contributing institutions.

**BraTS citations:** [Menze et al., 2015](https://doi.org/10.1109/TMI.2014.2377694); [Bakas et al., 2017](https://doi.org/10.1038/sdata.2017.117); [Bakas et al., 2018](https://arxiv.org/abs/1811.02629). The official data page also lists the [TCGA-GBM](https://doi.org/10.7937/K9/TCIA.2017.KLXWJJ1Q) and [TCGA-LGG](https://doi.org/10.7937/K9/TCIA.2017.GJQ7R0EF) data citations. We thank the dataset teams and contributing acquisition sites.

**Our SURF workflow:** Healthy IXI T2 scans were used for training; BraTS 2020 T2 scans and their reference annotations were used for external evaluation, not training. The reported run used the project's harmonised T2 inputs: the cohorts were standardised to a common spatial and slice representation for model input and evaluation. This project-level harmonisation is separate from the preprocessing already applied to the BraTS challenge release. See the [SURF benchmark protocol](https://github.com/HongyaoYang/Benchmarking_Brain_Anomaly_Detection/blob/main/docs/Experiment_Log_and_Protocol.md) for the cohort conventions, and use the historical run manifests for the exact settings of this ensemble. Original datasets are available from their providers, not from this repository.

## Award and recognition

SparK-cDDPM received **first place** in the Summer Undergraduate Research Fellowship (SURF) at the Academy of Life and Natural Sciences, Xi’an Jiaotong-Liverpool University. The award recognises the SURF project; it is separate from the model’s ranking in the [multi-method MRI benchmark](https://github.com/HongyaoYang/Benchmarking_Brain_Anomaly_Detection#2-current-9-way-benchmark-leaderboard).

## Repository structure and provenance

- `source/`: tracked source snapshot of [Conditioned-Diffusion-Models-UAD](https://github.com/FinnBehrendt/Conditioned-Diffusion-Models-UAD), commit `c5904a7`, including the shared implementation and configuration used by the SparK code.
- `analysis/`: SURF poster figure-generation script.
- `figures/`: recorded benchmark summaries.

The source snapshot is a detached clean worktree. **The exact relationship between this snapshot and the historical ensemble checkpoints has not been independently verified.** The figures represent the documented historical run and should not be claimed as results reproduced from this snapshot without checking run manifests and checkpoints.

## Reproducibility

Datasets, trained checkpoints and per-patient predictions are not included. The source environment files provide starting points but may require site-specific dependencies, model resources and path changes. The HPC results used a healthy IXI training workflow and BraTS2020 T2 evaluation; consult the original source documentation and SURF run manifests for preprocessing, split, inference and evaluation details before attempting a rerun.

The source is third-party material; check upstream attribution and licence terms before any public redistribution. This repository is a research snapshot, not a validated clinical tool.

