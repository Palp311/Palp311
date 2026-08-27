# Actividad Semanal 2: Mis datos y primer repositorio
**Estudiante:** Paul Alexis Lopez-Perez (Usuario GitHub: `Palp311`)  
**Curso:** Visualización de Datos (AGP3141)

---

### 1) Buscar inspiración: Repositorio seleccionado
* **Repositorio:** [mixOmicsTeam / mixOmics](https://github.com/mixOmicsTeam/mixOmics)
* **Enlace:** https://github.com/mixOmicsTeam/mixOmics

#### ¿Por qué elegí este repositorio y qué estructura/estilo copiaría?
Como estudiante de doctorado enfocado en la respuesta fisiológica y multi-ómica (ionómica, metabolómica y transcriptómica) de trigo candeal (*Triticum durum*) bajo estrés térmico, seleccioné **mixOmics**, el estándar en bioinformática y estadística multivariada para integración de datos biológicos (sPLS-DA, DIABLO).

Copiaría tres aspectos fundamentales de su diseño y código:
1. **Separación estricta entre algoritmos estadísticos y capas gráficas (`R/`):** Tienen modularizadas las funciones de computación matemática (como `pls.R` o `block.splsda.R`) de las funciones de visualización científica (`plotIndiv.R`, `plotVar.R`, `circosPlot.R`, `cim.R`). Esto hace que el código de visualización sea altamente mantenible y extensible a gráficos estilo *publication-ready*.
2. **Estructura de Compendio Científico y Pruebas Unitarias:** Utilizan el estándar `tests/testthat/` para garantizar que las funciones de visualización no se rompan cuando cambian las dimensiones de las matrices de datos, junto con una carpeta `vignettes/` con flujos de trabajo reproducibles de extremo a extremo.
3. **Documentación interactiva mediante `pkgdown` y Bioconductor:** Su `README.md` contiene insignias dinámicas (CI/CD status, Bioconductor downloads, coverage) y un índice visual claro con figuras de ejemplo (heatmaps, biplots, redes de correlación) que permiten al usuario entender el output gráfico antes de instalar la librería.

---

### 2) Crear su primer repositorio (Profile README)
* **Usuario de GitHub:** [`Palp311`](https://github.com/Palp311)
* **Repositorio de Perfil:** https://github.com/Palp311/Palp311

He configurado mi *Profile README* científico incorporando:
- Presentación de mis líneas de investigación doctoral (fisiología vegetal, estrés por calor en cereales, integración multi-ómica).
- Stack tecnológico e insignias de herramientas (R, Python, Quarto, Bioconductor, Git, LaTeX).
- Tarjetas interactivas de estadísticas de GitHub y lenguajes más utilizados con tema *Nord / High-Contrast Dark*.
- Enlaces a redes académicas y de contacto (ORCID, LinkedIn, Correo institucional).

---

### 3) Primer Fork Realizado
* **Repositorio forkeado:** [allisonhorst/palmerpenguins](https://github.com/allisonhorst/palmerpenguins) (y [Palp311/agp3141-pinguino](https://github.com/Palp311/agp3141-pinguino))
* **Enlace a mi Fork:** https://github.com/Palp311/agp3141-pinguino

**Procedimiento realizado:**
1. Navegué al repositorio oficial del proyecto del curso.
2. Hice clic en el botón superior derecho **"Fork"**.
3. Creé la copia en mi cuenta `Palp311`.
4. El repositorio quedó vinculado exitosamente para futuros ejercicios de graficación y análisis exploratorio en clase.

---

### 4) Draft de la Organización de Carpetas del Proyecto Final

Para el proyecto final del curso, estructuré un compendio reproducible orientado a la **visualización multi-capa de estrés térmico en trigo candeal (*Triticum durum* L., estadio Z65)**:

```text
trigo-candeal-calor-viz/
├── .gitignore
├── README.md
├── LICENSE
├── _quarto.yml
├── Makefile
├── environment/
│   ├── renv.lock                   # Entorno reproducible de R
│   └── requirements.txt            # Dependencias auxiliares en Python
├── data/
│   ├── 01_raw/                     # Datos crudos inmutables (solo lectura)
│   │   ├── ionomica_hojas_z65.csv
│   │   ├── metabolitos_gcms.xlsx
│   │   ├── recuentos_rnaseq_raw.tsv
│   │   └── fisiologia_gas_exchange.csv
│   ├── 02_processed/               # Datos normalizados, limpios e imputados
│   │   ├── multiomics_matched_matrix.rds
│   │   └── physiological_indices.csv
│   └── metadata/                   # Diccionario de variables y diseño de bloques
│       ├── diccionario_variables.md
│       └── diseno_experimental_split_plot.csv
├── src/
│   ├── 01_data_cleaning.R          # Preprocesamiento y control de calidad
│   ├── 02_exploratory_stats.R      # ANOVA, LMMs y pruebas de normalidad
│   ├── 03_multiomics_diablo.R      # Integración multivariada sPLS-DA (mixOmics)
│   └── 04_figures_generator.R      # Scripts dedicados a la exportación de figuras
├── figures/
│   ├── exploratory/                # Gráficos rápidos de diagnóstico (PNG)
│   ├── publication_ready/          # Figuras finales de alta resolución (300 DPI, PDF/SVG)
│   │   ├── fig1_fisiologia_calor.pdf
│   │   ├── fig2_pca_biplot_multiomico.svg
│   │   ├── fig3_circos_correlacion.png
│   │   └── fig4_volcano_rnaseq.pdf
│   └── biorender_schematics/       # Diagramas conceptuales y de muestreo Z65
└── reports/
    ├── report_final_curso.qmd      # Manuscrito reproducible en Quarto
    └── slides_presentacion.qmd     # Presentación de diapositivas interactivas
```

**Justificación de la estructura:**
* **Inmutabilidad de datos:** Los datos crudos en `data/01_raw/` jamás se modifican directamente, garantizando trazabilidad y reproducibilidad.
* **Modularidad secuencial:** El código en `src/` se ejecuta en secuencia numérica (`01_` a `04_`), facilitando la depuración y auditoría del flujo.
* **Estándar de publicación:** Se separan los borradores rápidos en `figures/exploratory/` de las figuras vectoriales escalables (`PDF`/`SVG` en `figures/publication_ready/`), cumpliendo con los requerimientos editoriales de revistas científicas de alto impacto.

---

### 5) Librería / Repositorio Fuera de lo Común: `BRRR` (R)
* **Repositorio:** [brooke-watson / BRRR](https://github.com/brooke-watson/BRRR)
* **Enlace:** https://github.com/brooke-watson/BRRR

#### ¿De qué se trata y por qué es genial?
Inspirado directamente en `beepr` (que usa sonidos de videojuegos de 8 bits), **`BRRR`** es un paquete de R que reproduce *ad-libs* y frases icónicas de más de 30 artistas de rap y hip-hop (como Gucci Mane diciendo *"BRRR!"*, Lil Jon gritando *"WHAT?!"*, Cardi B con *"Okurrr"* o DJ Khaled con *"Another One!"*) en el momento exacto en que termina una simulación, un modelo estadístico o un ciclo pesado de computación.

#### Ejemplo de uso:
```r
# Instalación desde GitHub
if(!require(devtools)) install.packages("devtools")
devtools::install_github("brooke-watson/BRRR")

library(BRRR)

# Correr un modelo lineal mixto pesado o simulación
modelo_lmm <- lme4::lmer(rendimiento ~ genotipo * temperatura + (1|bloque), data = datos_trigo)

# ¡Celebrar cuando termina con el sonido insignia de Gucci Mane!
skrrrahh(sound = "gucci") 

# O recibir una notificación con DJ Khaled tras generar un gráfico complejo:
skrrrahh(sound = "djkhaled") # "Another one!"
```

Es ideal para no quedarse mirando la consola mientras compilan pipelines de integración multi-ómica o renders pesados de Quarto/ggplot2.
