<div align="center">

# 👋 ¡Hola! Soy Paul Alexis Lopez-Perez
### 🌾 Estudiante de Doctorado en Ciencias de la Agricultura y Biotecnología Vegetal
**Pontificia Universidad Católica de Chile (PUC) & Instituto de Investigaciones Agropecuarias (INIA)**

[![ORCID](https://img.shields.io/badge/ORCID-0000--0002--xxxx--xxxx-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Paul_Lopez-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/)
[![GitHub followers](https://img.shields.io/github/followers/Palp311?label=Seguidores&style=social)](https://github.com/Palp311)
[![Profile Views](https://komarev.com/ghpvc/?username=Palp311&color=00e5bc&style=flat-square&label=Vistas+del+Perfil)](https://github.com/Palp311)

*Especializado en Fisiología Vegetal, Resiliencia al Estrés Térmico y Visualización de Datos Estadísticos Multi-Ómicos en Trigo Candeal (Triticum durum L.).*

</div>

---

## 🔬 Investigación y Perfil Académico

Soy agrónomo e investigador doctoral enfocado en la intersección de la **fisiología vegetal, la bioinformática y la ciencia de datos multi-ómica**.

* 🌾 **Investigación Doctoral Principal:** Caracterización de los mecanismos fisiológicos, hormonales y bioquímicos que confieren tolerancia al estrés por calor durante la antesis (Zadoks 65) en genotipos de trigo candeal (*Triticum durum* L.).
* 🧬 **Integración Multi-Ómica:** Integración tri-capa de **Ionómica** (balance y asignación mineral foliar), **Metabolómica** (metabolitos primarios vía GC-MS/LC-MS) y **Transcriptómica** (expresión diferencial vía RNA-seq) mediante modelos multivariados dispersos (`sPLS-DA` / `DIABLO`).
* 📊 **Visualización de Datos Reproducible:** Construcción de pipelines científicos reproducibles en **R**, **Python** y **Quarto**, diseñados bajo estándares editoriales de alto impacto (*Nature/Cell/Science*).

---

## 📁 Arquitectura del Proyecto Final de Visualización (`trigo-candeal-calor-viz`)

Como parte del curso de Visualización de Datos (AGP3141) y mis flujos doctorales, estructuro los compendios de investigación bajo rigurosos estándares de ciencia abierta y reproducibilidad:

```text
trigo-candeal-calor-viz/
├── .gitignore
├── README.md
├── LICENSE
├── _quarto.yml
├── Makefile
├── environment/
│   ├── renv.lock                   # Archivo de bloqueo del entorno de R (reproducibilidad)
│   └── requirements.txt            # Dependencias auxiliares en Python
├── data/
│   ├── 01_raw/                     # Datos crudos inmutables (solo lectura)
│   │   ├── ionomica_hojas_z65.csv
│   │   ├── metabolitos_gcms.xlsx
│   │   ├── recuentos_rnaseq_raw.tsv
│   │   └── fisiologia_gas_exchange.csv
│   ├── 02_processed/               # Matrices de datos procesadas, limpias e imputadas
│   │   ├── multiomics_matched_matrix.rds
│   │   └── physiological_indices.csv
│   └── metadata/                   # Diseño experimental y diccionario de variables
│       ├── diccionario_variables.md
│       └── diseno_experimental_split_plot.csv
├── src/
│   ├── 01_data_cleaning.R          # Control de calidad y preprocesamiento de matrices
│   ├── 02_exploratory_stats.R      # Modelos mixtos (LMM), ANOVA y pruebas de supuestos
│   ├── 03_multiomics_diablo.R      # Integración multi-bloque sPLS-DA (mixOmics)
│   └── 04_figures_generator.R      # Scripts dedicados a la exportación de gráficos vectoriales
├── figures/
│   ├── exploratory/                # Gráficos diagnósticos rápidos (PNG)
│   ├── publication_ready/          # Figuras vectoriales finales de alta resolución (300 DPI, PDF/SVG)
│   │   ├── fig1_fisiologia_calor.pdf
│   │   ├── fig2_pca_biplot_multiomico.svg
│   │   ├── fig3_circos_correlacion.png
│   │   └── fig4_volcano_rnaseq.pdf
│   └── biorender_schematics/       # Esquemas conceptuales y metodológicos de muestreo Z65
└── reports/
    ├── report_final_curso.qmd      # Manuscrito reproducible en Quarto
    └── slides_presentacion.qmd     # Presentación de diapositivas interactivas en HTML
```

---

## 🌟 Inspiración en Ciencia Abierta y Herramientas Novedosas

### 🏆 Repositorio Referente: [`mixOmics`](https://github.com/mixOmicsTeam/mixOmics)
* **Por qué inspira mi código:** El repositorio de `mixOmics` es el estándar de oro para separar el motor de cálculo estadístico de las capas de renderizado visual (`plotIndiv`, `plotVar`, `circosPlot`, `cim`). Su arquitectura modular en S4, pruebas unitarias automatizadas (`testthat`) y viñetas detalladas son el modelo que utilizo para organizar mis proyectos.

### 🎧 Paquete Curioso Favorito: [`BRRR`](https://github.com/brooke-watson/BRRR)
* **Notificaciones sonoras en R:** Una alternativa irreverente e interactiva a `beepr`. Con su función `skrrrahh()`, reproduce más de 50 sonidos y frases de hip-hop (como el *"BRRR!"* de Gucci Mane, el *"WHAT?!"* de Lil Jon o el *"Another One!"* de DJ Khaled) en el segundo exacto en que termina una simulación pesada, un modelo mixto o la compilación de un reporte en Quarto.

---

## 🛠️ Stack Tecnológico Científico y Computacional

| Dominio | Tecnologías y Herramientas |
| :--- | :--- |
| **Análisis Estadístico (R)** | `R` · `ggplot2` · `mixOmics` · `Bioconductor` · `emmeans` · `agricolae` · `lme4` · `ComplexHeatmap` |
| **Ciencia de Datos y ML (Python)** | `Python` · `pandas` · `scipy` · `statsmodels` · `scanpy` · `Hydra` · `uv` |
| **Publicación Científica y Viz** | `Quarto` · `LaTeX` · `BioRender` · `cnsplots` · `SVG / PDF Alta Densidad` |
| **Control de Versiones y Flujos** | `Git` · `GitHub Actions` · `Zotero` · `Linux / Zsh` |

---

## 📊 Actividad y Métricas de GitHub

<div align="center">
  <img height="160em" src="https://github-readme-stats.vercel.app/api?username=Palp311&show_icons=true&theme=nord&include_all_commits=true&count_private=true&hide_border=true" />
  <img height="160em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Palp311&layout=compact&theme=nord&hide_border=true&langs_count=6" />
</div>

---

## 📬 Contacto y Redes Académicas
* 📧 **Correo Institucional:** [p.lopez@uc.cl](mailto:p.lopez@uc.cl)
* 🏢 **Laboratorio:** Grupo de Fisiología Vegetal y Multi-Ómica, PUC Chile / INIA
* 🐧 **Fork del Curso:** [Palp311/agp3141-pinguino](https://github.com/Palp311/agp3141-pinguino)

<div align="center">
  <sub><i>"Transformando datos biológicos complejos en narrativas visuales rigurosas, reproducibles y de alto impacto."</i></sub>
</div>
