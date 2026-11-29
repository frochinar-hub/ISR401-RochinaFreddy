# TA-IND-02: Priorización de requisitos con MoSCoW, Kano y votación ponderada

**Asignatura:** Ingeniería de Requerimientos (ISR-401), cuarto nivel, paralelo B. **Estudiante:** Rochina Rochina Freddy David. **Período:** SPA 2026–2027. **Dominio asignado:** GAD parroquial: trámites y permisos.

Este trabajo individual aplica tres técnicas de priorización a veinte requisitos (12 funcionales y ocho de calidad): clasificación MoSCoW, cuestionario Kano a cinco personas y votación ponderada de cien puntos a tres personas, con la comparación de los órdenes mediante la correlación de Spearman.

## Archivos del proyecto

- `main.tex` y `main.pdf`: informe y PDF compilado.
- `referencias.bib`: referencias en estilo IEEE, procesadas con BibTeX.
- `secciones/00-fundamento.tex`: fundamento de las tres técnicas.
- `secciones/01-requisitos.tex`: dominio, partes interesadas y catálogo de veinte requisitos.
- `secciones/02-moscow.tex`: priorización, justificación y esfuerzo por requisito.
- `secciones/03-kano.tex`: instrumento y clasificación de ocho características.
- `secciones/04-votacion.tex`: resultados de la votación ponderada.
- `secciones/05-comparacion.tex`: comparación de los tres órdenes y Spearman.
- `secciones/06-decision.tex`: lista priorizada para la primera versión.
- `secciones/07-uso-ia.tex`: declaración de uso de inteligencia artificial.
- `datos/requisitos.csv`: catálogo de requisitos con criterio de verificación y pregunta de validación.
- `datos/priorizacion.csv`: categoría MoSCoW, justificación y esfuerzo por requisito.
- `datos/kano.csv`: pares de respuestas funcional y disfuncional por participante.
- `datos/votacion.csv`: puntos asignados por cada votante a cada requisito.
- `scripts/calculos.py`: validaciones, orden por votación y correlación de Spearman.
- `scripts/kano.py`: clasificación de cada característica con la tabla de evaluación de Kano.
- `scripts/hashes.py`: cálculo de huellas SHA-256 para el manifiesto.
- `evidencias/MANIFIESTO.md`: registro de participantes sin datos personales y huellas SHA-256.
- `.gitignore`: exclusión de archivos auxiliares, sin excluir `main.pdf`.

Los archivos `datos/calculos.csv`, `datos/resumen.txt` y `datos/kano_clasificacion.csv` se generan al ejecutar los scripts.

## Reproducción de cálculos y compilación

Entorno: Python 3 con `pandas`, y TeX Live o MiKTeX con `IEEEtran.bst`, `inputenc`, `fontenc`, `babel`, `geometry`, `booktabs`, `longtable`, `array`, `graphicx` e `hyperref`. El documento utiliza pdfLaTeX y BibTeX, no Biber.

Desde `TA-IND-02/`:

```bash
python3 scripts/kano.py
python3 scripts/calculos.py
pdflatex -interaction=nonstopmode -halt-on-error main.tex
bibtex main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

`scripts/calculos.py` lee `datos/requisitos.csv`, `datos/priorizacion.csv` y `datos/votacion.csv`, comprueba que cada votante sume 100 puntos y que el esfuerzo de los requisitos Must no supere el 60 %, y escribe `datos/calculos.csv` y `datos/resumen.txt`. `scripts/kano.py` lee `datos/kano.csv` y escribe `datos/kano_clasificacion.csv`.

## Política de evidencias y protección de datos

Los consentimientos firmados y cualquier otra evidencia con datos personales se conservan en una carpeta institucional privada (cuenta @uteq.edu.ec) compartida con el docente y no se publican en GitHub. El manifiesto registra, por participante, el código, el nombre del archivo privado, la fecha, la duración y la huella SHA-256. Cambiar cualquier byte de un archivo requiere recalcular su huella. Las respuestas de participantes no equivalen a una muestra probabilística y sus resultados no se generalizan a toda la población del dominio.

## Clonación

```bash
git clone https://github.com/frochinar-hub/ISR401-RochinaFreddy.git
cd ISR401-RochinaFreddy/TA-IND-02
```
