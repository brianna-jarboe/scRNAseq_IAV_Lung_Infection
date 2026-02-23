# 10X scRNA-seq Lung Demo (Boyd et al. PRJNA613670)

The repository includes R markdown notebooks as well as CellRanger SLURM submission script for re-analysis of influenza infect lung scRNAseq data from Boyd et al. (Nature 2020, BioProject PRJNA613670) as part of a re-analysis used in:

- Jarboe B, Shubina M, Langlois RA, Boyd DF, Balachandran S. Lung cell fates during influenza. *Cell Research* 2025;35:707–718.

## Contents

- `all_celltype_initial_processing.Rmd` – initial QC, filtering, normalization, and clustering across all cell types, starting from CellRanger outputs.
- `immune_cell_subset.Rmd` – subsetting of immune populations and preparation of objects for focused downstream analyses.
- `epithelial_stromal_cells_final_plots.Rmd` – generation of final figures for epithelial and stromal cell subsets used in the review.
- `immune_cells_final_plots.Rmd` – generation of final figures for immune cell subsets used in the review.
- `cell_ranger_slurm_job.sb` – example SLURM submission script to run CellRanger on an HPC cluster.



