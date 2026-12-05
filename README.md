# RetoFlex

Clasificación automática y análisis exploratorio de tickets de mantenimiento correctivo en una planta de moldeo por inyección (10,166 tickets, 92 equipos, enero 2025 – agosto 2026).

Repositorio: https://github.com/Mattanaka343/RetoFlex.git

## Problemas abordados
1. **Clasificación de texto:** predecir el dispositivo afectado a partir de la descripción de cierre (TF-IDF / embeddings con SVM y bosque aleatorio; segundo enfoque jerárquico sobre 285 clases con SMOTE).
2. **Análisis de downtime:** identificar equipos, fallas y momentos que concentran el tiempo de paro; prueba de ajuste exponencial al tiempo entre fallas (KS y Cramér-von Mises con bootstrap paramétrico).

## Estructura
| Carpeta | Contenido |
|---|---|
| `Data/` | Resumen de downtime (`Resumen_Downtime_Current.xlsx`) |
| `Noteboks/` | Notebook de EDA (`EDA_2_completo_es.ipynb`) y modelos (`Model.qmd`, `_quarto.yml`) |
| `Reports/` | Reportes HTML (`EDA.html`, `Model.html`) y reporte en LaTeX (`LatexReport/reporte.tex`, `reporte.pdf`) |
| `Presentation/` | Presentación final (HTML/PDF) y notas del orador |
| `Figures/`, `Scripts/` | Figuras y scripts auxiliares |

## Instalación
```bash
pip install -r requirements.txt
```
Dependencias: numpy, pandas, sentence-transformers, scikit-learn, nltk, imbalanced-learn, ipywidgets.

## Reporte en PDF
```bash
cd Reports/LatexReport
tectonic reporte.tex   # o pdflatex reporte.tex
```

## Autores
Mateo Yáñez Tanaka, Diego Barragán Castillo, Fernando Ramos Valdez — Tecnológico de Monterrey.
