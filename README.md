# Proyecto Final — Minería de Datos: Deserción en la Formación Profesional Integral (SENA)

Proceso completo de KDD sobre el dataset público de deserción por ficha de formación del SENA: selección y contexto de los datos, preprocesamiento, transformación, una tarea descriptiva (clustering) y una tarea predictiva (clasificación), integrando ambos hallazgos en recomendaciones de negocio.

## Preguntas de negocio

- **Descriptiva:** ¿qué perfiles de ficha existen según su tamaño, duración y modalidad, y cómo se comporta la deserción en cada uno?
- **Predictiva:** ¿se puede anticipar, con la información disponible al crear la ficha, si terminará en riesgo de deserción?

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Proyecto_Final_Desercion_SENA.ipynb` | Notebook completo y ejecutado: preprocesamiento, transformación, clustering, clasificación, evaluación e integración. |
| `Informe_Desercion_SENA.docx` | Informe corto (2 páginas) para audiencia no técnica con los hallazgos y recomendaciones. |
| `desercion_procesado_final.csv` | Dataset de salida, ya limpio y con las variables `CLUSTER` y `ALTO_RIESGO` calculadas. |

## Dataset fuente

El dataset original (**42,080 fichas**, 15 columnas) es público y se descarga directamente de Datos Abiertos Colombia:

**[DESERCIÓN DE LA FORMACIÓN PROFESIONAL INTEGRAL — datos.gov.co](https://www.datos.gov.co/Trabajo/DESERCION-DE-LA-FORMACI-N-PROFESIONAL-INTEGRAL/u4ze-bi7k)**

No se incluye el CSV crudo en este repositorio por su tamaño (~10 MB); para reproducir el notebook, descarga el archivo del enlace anterior y colócalo en una carpeta `datasets/` junto al notebook (el nombre puede variar por la fecha de exportación — el notebook lo localiza automáticamente).

## Resumen de resultados

- **Clustering (K=4):** cuatro perfiles de ficha con comportamientos de deserción muy distintos; los cursos cortos virtuales y masivos desertan más del triple que el resto (6.79% vs. 1.6–2.1%).
- **Clasificación (Gradient Boosting):** ROC-AUC de 0.85 y recall de 73% sobre fichas en riesgo, comparado contra Regresión Logística y Random Forest con validación cruzada de 5 folds.
- **Integración:** el modelo comete más errores justo en los segmentos de mayor deserción real (Tecnólogo de larga duración y cursos virtuales masivos), lo que orienta dónde reforzar tanto el acompañamiento como el propio modelo.

Detalle completo de cada decisión (tratamiento de outliers, justificación de codificación/escalado, elección de K, comparación de modelos) dentro del notebook.
