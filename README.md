# Harshit Jindia

**Computational Biologist | Bioinformatics & Data Science**

M.S. in Biomedical Engineering, University of Florida

I build reproducible computational workflows for transcriptomics, single-cell and spatial omics, and biological data analysis. My work combines statistical modeling, machine learning, biological interpretation, and high-performance computing to turn complex datasets into interpretable results.


## Portfolio development timeline

The reusable omics workflows draw on research analysis scripts developed on an HPC environment before this portfolio was published. Archived source-file modification dates span July 20–November 20, 2026. The public examples were reorganized, generalized, documented and tested on December 2, 2026; GitHub commit dates reflect that publication and refactoring, not the original research timeline. The newly created ML benchmark and deep autoencoder are separate portfolio demonstrations developed in December 2026.

## Machine learning & deep learning

| Project | What it demonstrates | Stack |
| --- | --- | --- |
| [Biomedical ML benchmark](https://github.com/HarshJindia/biomedical-ml-benchmark) | Training-only cross-validation, logistic regression, random forest, SVM, multilayer neural network, held-out metrics and interpretation | Python · scikit-learn |
| [Single-cell deep autoencoder](https://github.com/HarshJindia/single-cell-deep-autoencoder) | Neural network from scratch, backpropagation, Adam, donor-held-out validation, PCA baseline comparison | Python · NumPy |
| [Machine learning for PBMC cell types](https://github.com/HarshJindia/pbmc_cell_type_ml) | Seurat preprocessing, PCA, Random Forest and XGBoost evaluation | R · Seurat · XGBoost |

## Reusable analysis workflows

| Repository | Focus | Stack |
| --- | --- | --- |
| [Matched single-cell multi-omics](https://github.com/HarshJindia/reproducible-single-cell-multiomics) | Matched RNA–ATAC programs, feature coverage, Seurat and Shiny visualization | Python · R · Seurat |
| [Pseudobulk differential expression](https://github.com/HarshJindia/pseudobulk-differential-expression) | Donor-aware count aggregation, paired statistics and edgeR | Python · R · edgeR |
| [Pathway enrichment & GSEA](https://github.com/HarshJindia/pathway-enrichment-gsea) | Complete gene ranking, preranked enrichment and result preparation | Python · R · fgsea |
| [Trajectory & pseudotime](https://github.com/HarshJindia/trajectory-pseudotime-analysis) | Monocle3 root selection, pseudotime bins and coverage | Python · R · Monocle3 |
| [TCR repertoire analysis](https://github.com/HarshJindia/tcr-repertoire-analysis) | Within-sample clonal overlap and repertoire summaries | Python · pandas |
| [Spatial transcriptomics QC](https://github.com/HarshJindia/spatial-transcriptomics-qc) | Exact spot alignment, coverage and spatial expression visualization | Python · Matplotlib |
| [Cell–cell communication reports](https://github.com/HarshJindia/cell-cell-communication-reports) | QC and visualization of precomputed group-level communication results | Python · pandas |
| [HPC workflow automation](https://github.com/HarshJindia/bioinformatics-hpc-workflows) | Manifest validation, SLURM job arrays and reproducible job outputs | Python · Bash · SLURM |

Each repository has standalone documentation, examples and validation tests. These method demonstrations use synthetic data, while the projects below use published datasets.

## Selected public-data projects

| Project | What it demonstrates | Stack |
| --- | --- | --- |
| [Single-cell & spatial transcriptomics](https://github.com/HarshJindia/llm_guided_scrna_spatial_mouse_brain) | Marker-based cell annotation, LLM-assisted review, and spatial signature mapping in mouse brain | Python · Scanpy · Squidpy |
| [RNA velocity & developmental trajectories](https://github.com/HarshJindia/scvelo-pancreas-dentategyrus-analysis) | Standard versus dynamical RNA velocity, latent time, and gene-level phase portraits | Python · scVelo · Scanpy |
| [Lung cancer scRNA-seq analysis](https://github.com/HarshJindia/scrna-gse131907-protease-singler-edger-analysis) | Cell annotation, expression summaries, module scoring and pseudobulk DE | R · SingleR · edgeR |

## Selected visualizations

<p align="center">
  <a href="https://github.com/HarshJindia/scvelo-pancreas-dentategyrus-analysis">
    <img width="46%" alt="Pancreas RNA velocity stream plot" src="https://raw.githubusercontent.com/HarshJindia/scvelo-pancreas-dentategyrus-analysis/main/figures/scvelo__03_velocity_stream.png">
  </a>
  <a href="https://github.com/HarshJindia/llm_guided_scrna_spatial_mouse_brain">
    <img width="46%" alt="Mouse brain spatial transcriptomics cell-type signatures" src="https://raw.githubusercontent.com/HarshJindia/llm_guided_scrna_spatial_mouse_brain/main/outputs/spatial_scatter_dominant_celltype_v2.png">
  </a>
</p>

RNA velocity in developmental pancreas (left) and spatial cell-type signature mapping in mouse brain (right). Both are drawn from the public projects linked above.

## Technical experience

| Area | Tools & methods |
| --- | --- |
| Programming | R, Python, SQL, Bash |
| Single-cell & multi-omics | Seurat, Scanpy, SingleR, Monocle3; scRNA-seq, scATAC-seq, CITE-seq, TEA-seq |
| Statistics & interpretation | Pseudobulk differential expression, donor-aware comparisons, pathway enrichment, trajectory analysis |
| Machine learning | scikit-learn, Random Forest, XGBoost, neural networks, autoencoders, PCA, cross-validation, model evaluation |
| Reproducible computing | Git, SLURM, Docker, Nextflow, Snakemake |
| Visualization | ggplot2, Matplotlib, single-cell embeddings, publication-oriented figures |

## Research interests

Immune-cell heterogeneity, multi-omics integration, pathway-level analysis, cell-state transitions, and reproducible computational methods for biological discovery.

This portfolio focuses on public-data projects and independently shareable methods. Research datasets and unpublished results are not included.
