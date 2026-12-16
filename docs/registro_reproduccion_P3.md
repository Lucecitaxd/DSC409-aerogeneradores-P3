# Registro de reproducción y auditoría P3 (Anexo C)

Dos columnas: la **ejecución del equipo** (la que genera los archivos de `results/`) y la **reproducción independiente**, que hará una integrante distinta de quien armó el notebook, desde un entorno limpio. La segunda columna se deja en blanco a propósito: la llena quien reproduce, con lo que obtenga.

## Criterio acordado antes de auditar

La reproducción es exitosa si: (1) coinciden exactamente las huellas de configuración, partición y píxeles, y los parámetros de las redes (el notebook se detiene si no); (2) la bitácora tiene 50 registros; (3) las decisiones sobre H1 y H2 son las mismas; y (4) cada media de F1 de extremo a extremo queda dentro de una desviación estándar de la de la ejecución del equipo. En otro hardware (por ejemplo, GPU) **no** se espera que cada semilla dé el mismo valor (ver §5 del informe).

## Registro

| Campo | Ejecución del equipo (16 dic 2026) | Reproducción independiente |
|---|---|---|
| Quién | Notebook armado y ejecutado con apoyo de IA (Claude) a partir de v2.0, por encargo del equipo | Luz María Marquez Agundez: ______ |
| Fecha y hora | 16 dic 2026, 01:41-02:03 UTC (corrida que generó `results/`) | ______ |
| Entorno | Contenedor Linux en la nube, CPU de 4 núcleos, sin GPU, 16 GB de RAM; entorno virtual nuevo creado para la corrida | ______ (p. ej., Google Colab, sesión nueva, T4 GPU o CPU) |
| Versiones | Python 3.13.18; TensorFlow 2.22.0 (tensorflow-cpu); Keras 3.16.0; NumPy 2.5.5; pandas 3.1.2; scikit-learn 1.10.0; SciPy 1.18.1; OpenCV 5.1.0; Matplotlib 3.11.2 (`results/entorno_P3.json`) | ______ (copiar de su `entorno_P3.json`) |
| Dependencias | `python -m venv` + `pip install` de `requirements.txt` | ______ |
| Pasos | 1) clonar el repo; 2) `pip install -r requirements.txt`; 3) `cd notebooks && jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=-1 03_artefacto_v3.0.ipynb --output-dir ../results --output 03_artefacto_v3.0_ejecutado.ipynb` | ______ |
| Semillas | 0 a 9 | ______ |
| Huella de configuración | `73f07b7d36ab382638e76693e74544cb3d969da82da05cdc48ff0d37056b0747` | ______ |
| Huella de partición | `712d7574697693a6ecd6d89c24ee2d5b012b0221af278741283dc54770776ebe` | ______ |
| Huella de píxeles | `9fe8a3beb64b367dce8db724c79e92559f11c1645d7009e028ea41d6fc87deb9` | ______ |
| Parámetros | red 1: 3 705 921; redes 2 y 3: 3 706 051; red única: 3 706 506; LVQ: 576 | ______ |
| Registros de la bitácora | 50 | ______ |
| Tiempo total | 21.5 min | ______ |
| F1 en prueba C1 / C2 / C3 | 0.166 ± 0.069 / 0.169 ± 0.079 / 0.144 ± 0.055 | ______ |
| Decisión H1 (C2 − C1) | No se rechaza H0 (ΔF1 = +0.003; p = 0.933) | ______ |
| Decisión H2 (C3 − C1) | Se rechaza H0 (ΔF1 = −0.023; p = 0.025; Holm 0.049) | ______ |
| Semillas con colapso de la red 1 | 0, 1 y 3 | ______ |
| Discrepancias | Ver abajo | ______ |
| ¿Exitosa según el criterio? | (no aplica: es la referencia) | ______ |

## Discrepancias de la ejecución del equipo

1. **Frente al borrador del paper.** El borrador reporta C1 0.174, C2 0.190, C3 0.147 y H2 con p = 0.060 (no se rechaza). Esa ejecución no tiene archivos en ningún repositorio, así que no se pudo comparar semilla por semilla. Esta ejecución da 0.166 / 0.169 / 0.144 y **H2 sí se rechaza** (p = 0.025). Coinciden: las semillas en que colapsa la red 1 (0, 1 y 3), el colapso de la red única en la semilla 4 y el orden de magnitud de todas las métricas. El borrador no menciona el colapso de la red única en la semilla 1.
2. **Frente a P2 en validación.** 0 de 30 valores por semilla iguales a 3 decimales; diferencia absoluta media 0.072 (P2: GPU, TF 2.21.0; P3: CPU, TF 2.22.0).
3. **Huellas del notebook y de la configuración.** El borrador cita `04c9cc6e…` (notebook) y `6f951c16…` (configuración). Esos archivos no existen en el repo ni en los archivos del proyecto; el v3.0 de este repo se reconstruyó a partir de v2.0 (ver `registro_cambios.md`) y sus huellas son `54d23d68…` (notebook con el que se generó `results/`; tras cambiar solo la URL del repo, el notebook actual es `055dbeec…`) y `73f07b7d…` (configuración). La partición sí coincide (`712d7574…`).
4. **Dos corridas completas en la prueba.** La primera (01:16-01:37 UTC) se descartó porque la Fig. 3 rotulaba con la moda de todas las predicciones de C2 (casi siempre «sin falla») en vez de la falla más frecuente. Se corrigió solo esa línea de la figura y se repitió todo. Antes de eso hubo una prueba de humo con 1 época y 3 semillas, solo para verificar que el código corre; sus cifras no se guardaron ni se usan. Ninguna configuración cambió. Las dos corridas completas dieron predicciones idénticas byte a byte.
