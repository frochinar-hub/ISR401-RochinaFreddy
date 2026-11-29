# TA-IND-02: Priorización de requisitos con MoSCoW, Kano y votación ponderada

**Asignatura:** Ingeniería de Requerimientos (ISR-401), cuarto nivel, paralelo B. **Estudiante:** Rochina Rochina Freddy David. **Período:** SPA 2026–2027. **Dominio asignado:** GAD parroquial: trámites y permisos. **Fecha límite de entrega:** 28/11/2026 a las 23:59.

Este trabajo individual aplica tres técnicas de priorización a veinte requisitos (doce funcionales y ocho de calidad): clasificación MoSCoW, cuestionario Kano a cinco personas y votación ponderada de cien puntos a tres personas, con la comparación de los órdenes mediante la correlación de Spearman.

## Archivos del proyecto

* `main.tex` y `main.pdf`: informe y PDF compilado.

* `referencias.bib`: referencias en estilo IEEE, procesadas con BibTeX.

* `secciones/`: archivos fuente en LaTeX de cada sección del informe (`00-fundamento.tex` a `07-uso-ia.tex`).

* `datos/requisitos.csv`: catálogo de requisitos con criterio de verificación y pregunta de validación.

* `datos/MosCow.csv`: categoría MoSCoW, justificación y esfuerzo por requisito.

* `datos/caracteristicas_kano.csv`: correspondencia entre características Kano y requisitos.

* `datos/instrumento_kano.csv`: instrumento Kano de preguntas funcionales y disfuncionales.

* `datos/kano_respuestas.csv`: pares de respuestas funcional y disfuncional por participante.

* `datos/respuestas_kano.csv`: registro de respuestas aplicadas del cuestionario Kano.

* `datos/kano_clasificacion.csv`: clasificación resultante por característica de Kano.

* `datos/votacion.csv`: puntos asignados por cada votante a cada requisito.

* `datos/votos.csv`: tabulación individual de votos por participante.

* `datos/decision.csv`: lista de requisitos priorizados para la primera versión.

* `datos/calcular_resultados.py`: cálculo de resultados, orden por votación y correlación de Spearman.

* `evidencias/MANIFIESTO.md`: registro de participantes sin datos personales y huellas SHA-256.

* `gitignore.txt`: plantilla de exclusión de archivos auxiliares de compilación.

## Reproducción de cálculos y compilación

Entorno: Python 3 y TeX Live o MiKTeX con `IEEEtran.bst`, `inputenc`, `fontenc`, `babel`, `geometry`, `booktabs`, `longtable`, `array`, `graphicx` e `hyperref`. El documento utiliza pdfLaTeX y BibTeX, no Biber.

Desde `TA-IND-02/`:

```bash
python3 datos/calcular_resultados.py
pdflatex -interaction=nonstopmode -halt-on-error main.tex
bibtex main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

## Política de evidencias y protección de datos

Los consentimientos firmados y cualquier otra evidencia con datos personales se conservan en una carpeta institucional privada (cuenta `@uteq.edu.ec`) compartida con el docente y no se publican en GitHub. El manifiesto registra, por participante, el código, el nombre del archivo privado, la fecha, la duración y la huella SHA-256. Cambiar cualquier byte de un archivo requiere recalcular su huella. Las respuestas de participantes no equivalen a una muestra probabilística y sus resultados no se generalizan a toda la población del dominio.

## Clonación

```bash
git clone https://github.com/frochinar-hub/ISR401-RochinaFreddy.git
cd ISR401-RochinaFreddy/TA-IND-02
```