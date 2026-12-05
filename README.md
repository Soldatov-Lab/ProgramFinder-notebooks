# ProgramFinder Notebooks

Tutorial notebooks for [ProgramFinder](https://github.com/Soldatov-Lab/ProgramFinder):

- `pbmc10k_rna.ipynb` — Unimodal RNA program discovery on 11,306 10x PBMC 10k nuclei (`clip="auto"`, unimodal PCA prefix-CCA `tl.rank_scan`, JADE gICA, and leak-free `cv_folds=2` feature-split GLM).
- `pbmc10k_multiome.ipynb` — Paired RNA + ATAC program discovery on the same 11,306 PBMC 10k nuclei (MCV weight sweep, prefix-CCA `tl.joint_rank_scan`, modality-balanced JADE, and cross-modal `cv_folds=2` feature-split GLM).
