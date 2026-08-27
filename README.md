<div align="center">

    # 👋 Hi, I'm Paul Alexis Lopez-Perez
    ### 🌾 PhD Student in Agricultural Sciences & Plant Biotechnology
    **Pontificia Universidad Católica de Chile (PUC) & Instituto de Investigaciones Agropecuarias (INIA)**

    [![ORCID](https://img.shields.io/badge/ORCID-0000--0002--xxxx--xxxx-A6CE39?logo=orcid&logoColor=white)](https://orcid.
  org/)
    [![LinkedIn](https://img.shields.io/badge/LinkedIn-Paul_Lopez-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.
  com/)
    [![GitHub followers](https://img.shields.io/github/followers/Palp311?label=Follow&style=social)](https://github.
  com/Palp311)
    [![Profile Views](https://komarev.com/ghpvc/?username=Palp311&color=00e5bc&style=flat-square&label=Profile+
  Views)](https://github.com/Palp311)

    <p align="center">
      <em>Specializing in Plant Physiology, Heat Stress Resilience, and Multi-Omics Statistical Data Visualization in Durum
  Wheat (<i>Triticum durum</i> L.).</em>
    </p>

    </div>

    ---

    ## 🔬 Research & Academic Background

    I am an agronomist and doctoral researcher working at the intersection of **plant physiology, statistical genetics, and
  multi-omic data science**.

    - 🌾 **Primary Doctoral Research:** Deciphering the physiological and biochemical mechanisms conferring heat stress
  tolerance during anthesis (Zadoks 65) in *Triticum durum* genotypes.
    - 🧬 **Multi-Omics Data Integration:** Tri-layer integration of **Ionomics** (mineral allocation), **Metabolomics** (GC-
  MS/LC-MS primary metabolites), and **Transcriptomics** (RNA-seq differential expression) using sparse multivariate
  algorithms (`sPLS-DA` / `DIABLO`).
    - 📊 **Reproducible Data Visualization:** Building publication-grade visual workflows in **R**, **Python**, and
  **Quarto** aligned with *Nature/Cell/Science* standards.

    ---

    ## 📁 Data Visualization Final Project Architecture (`trigo-candeal-calor-viz`)

    As part of my Data Visualization coursework (AGP3141) and PhD workflows, I structure research compendia following strict
  open-science reproducibility standards:

    ```text
    trigo-candeal-calor-viz/
    ├── .gitignore
    ├── README.md
    ├── LICENSE
    ├── _quarto.yml
    ├── Makefile
    ├── environment/
    │   ├── renv.lock                   # R environment lockfile (reproducibility)
    │   └── requirements.txt            # Python dependencies
    ├── data/
    │   ├── 01_raw/                     # Immutable raw datasets (read-only)
    │   │   ├── ionomica_hojas_z65.csv
    │   │   ├── metabolitos_gcms.xlsx
    │   │   ├── recuentos_rnaseq_raw.tsv
    │   │   └── fisiologia_gas_exchange.csv
    │   ├── 02_processed/               # Cleaned, normalized & imputed data matrices
    │   │   ├── multiomics_matched_matrix.rds
    │   │   └── physiological_indices.csv
    │   └── metadata/                   # Experimental design & variable dictionary
    │       ├── diccionario_variables.md
    │       └── diseno_experimental_split_plot.csv
    ├── src/
    │   ├── 01_data_cleaning.R          # Quality control and preprocessing
    │   ├── 02_exploratory_stats.R      # Mixed models (LMM), ANOVA & normality tests
    │   ├── 03_multiomics_diablo.R      # Sparse PLS-DA multi-block integration
    │   └── 04_figures_generator.R      # Vector-based figure export scripts
    ├── figures/
    │   ├── exploratory/                # Rapid diagnostic plots (PNG)
    │   ├── publication_ready/          # Publication-ready vector figures (300 DPI, PDF/SVG)
    │   │   ├── fig1_fisiologia_calor.pdf
    │   │   ├── fig2_pca_biplot_multiomico.svg
    │   │   ├── fig3_circos_correlacion.png
    │   │   └── fig4_volcano_rnaseq.pdf
    │   └── biorender_schematics/       # Conceptual schematics & sampling workflows
    └── reports/
        ├── report_final_curso.qmd      # Reproducible final report in Quarto
        └── slides_presentacion.qmd     # Interactive HTML presentation
