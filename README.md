# Harshit Jindia

**Computational Biologist | Bioinformatics | Machine Learning**

M.S. Biomedical Engineering, University of Florida

I develop reproducible computational workflows for single-cell and spatial omics, biological data analysis, and machine learning. My work spans Python, R, statistical modeling, deep learning, and high-performance computing.

## Featured projects

### [Xenium lung cancer spatial transcriptomics and deep learning](https://github.com/HarshJindia/xenium-lung-cancer-spatial-analysis)

A public-data study combining spatial transcriptomics, quantitative method benchmarking, and image-based machine learning.

- Analyzed **257,430 cells** from a human lung adenocarcinoma Xenium Prime 5K dataset.
- Compared five preprocessing and embedding workflows across 20 clustering configurations.
- Trained a PyTorch autoencoder that reduced held-out reconstruction error by **2.28%** relative to PCA.
- Benchmarked a CNN against gradient boosting on 36,868 held-out microscopy patches; average precision improved from 0.083 to 0.196.

**Tools:** Python, Scanpy, AnnData, scikit-learn, PyTorch, SLURM, NVIDIA A100.

[Live dashboard](https://xenium-lung-cancer-harshjindia.streamlit.app/) · [Scientific report](https://github.com/HarshJindia/xenium-lung-cancer-spatial-analysis/blob/main/reports/Xenium_Lung_Cancer_ML_Scientific_Report.pdf)

The core analysis is complete, with code, aggregate results and automated tests available. This is an exploratory single-specimen benchmark, not a clinical validation study.

### [Single-cell foundation model benchmark](https://github.com/HarshJindia/single-cell-foundation-model-benchmark)

A comparison of PCA, scVI and hosted scGPT, Geneformer and UCE representations using public human lung single-cell data.

- Evaluated **62,160 cells**, 28 annotated cell types and three held-out donors across eight model configurations.
- Compared native and 50-dimensional representations using the same downstream classifier.
- scGPT (50D) achieved **88.68% mean accuracy**, compared with 88.24% for PCA, with approximately 13-fold lower downstream runtime than native scGPT embeddings.

**Tools:** Python, PyTorch, scVI, CELLxGENE Census, scikit-learn, Streamlit, GitHub Actions.

[Scientific report](https://github.com/HarshJindia/single-cell-foundation-model-benchmark/blob/main/reports/foundation_model_report.pdf) · [Benchmark figures](https://github.com/HarshJindia/single-cell-foundation-model-benchmark/blob/main/reports/benchmark_figures.pdf)

## AI and machine learning

| Project | Focus |
| --- | --- |
| [Agentic bioinformatics workflows](https://github.com/HarshJindia/agentic-bioinformatics-workflows) | Structured scientific tool orchestration, LLM integration, evaluation and approval gates |
| [Biomedical ML benchmark](https://github.com/HarshJindia/biomedical-ml-benchmark) | Model comparison, cross-validation, held-out evaluation and interpretation |
| [Single-cell deep autoencoder](https://github.com/HarshJindia/single-cell-deep-autoencoder) | Neural network implementation, representation learning and donor-held-out evaluation |
| [PBMC cell-type classification](https://github.com/HarshJindia/pbmc_cell_type_ml) | Seurat preprocessing, PCA, random forest and XGBoost |

## Bioinformatics and public-data projects

| Project | Focus |
| --- | --- |
| [Matched single-cell multi-omics](https://github.com/HarshJindia/reproducible-single-cell-multiomics) | RNA and ATAC integration, feature coverage and visualization |
| [Lung cancer scRNA-seq](https://github.com/HarshJindia/scrna-gse131907-protease-singler-edger-analysis) | Cell annotation and donor-aware expression analysis |
| [Single-cell and spatial transcriptomics](https://github.com/HarshJindia/llm_guided_scrna_spatial_mouse_brain) | Cell annotation, LLM-assisted review and spatial visualization |
| [RNA velocity](https://github.com/HarshJindia/scvelo-pancreas-dentategyrus-analysis) | Standard and dynamical velocity models and developmental trajectories |

### Reusable analysis workflows

- [Pseudobulk differential expression](https://github.com/HarshJindia/pseudobulk-differential-expression)
- [Pathway enrichment and GSEA](https://github.com/HarshJindia/pathway-enrichment-gsea)
- [Trajectory and pseudotime analysis](https://github.com/HarshJindia/trajectory-pseudotime-analysis)
- [TCR repertoire analysis](https://github.com/HarshJindia/tcr-repertoire-analysis)
- [Spatial transcriptomics QC](https://github.com/HarshJindia/spatial-transcriptomics-qc)
- [Cell-cell communication reporting](https://github.com/HarshJindia/cell-cell-communication-reports)
- [HPC workflow automation](https://github.com/HarshJindia/bioinformatics-hpc-workflows)

## Technical skills

| Area | Tools and methods |
| --- | --- |
| Programming | Python, R, SQL, Bash |
| Single-cell and spatial omics | Scanpy, Seurat, AnnData, Squidpy, scVelo, Monocle3, SingleR; scRNA-seq, scATAC-seq, CITE-seq, TEA-seq, Xenium |
| Statistical analysis | Pseudobulk, donor-aware comparisons, differential expression, enrichment analysis, trajectory analysis |
| Machine learning | PyTorch, scikit-learn, XGBoost, CNNs, autoencoders, scVI, foundation-model embedding evaluation |
| Generative AI | Structured outputs, tool calling, LLM API integration, bounded agentic workflows |
| Computing and engineering | SLURM, Git, Docker, Nextflow, Snakemake, FastAPI |
| Visualization | Matplotlib, ggplot2, Shiny, Streamlit |

---

The portfolio contains public-data projects and shareable workflow demonstrations. Earlier research-derived workflows were developed on HPC during July–November 2026 and adapted for public release in December 2026. GitHub commits reflect publication and refactoring dates. Unpublished research datasets are not included.
