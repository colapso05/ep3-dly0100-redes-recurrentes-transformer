# Deep Learning · Evaluación Parcial 3

Duoc UC · DLY0100 · Sección 007D_OLS

La evaluación tiene dos entregables. Cada cuaderno incluye código, explicación, resultados guardados y conclusiones.

| Entregable | Contenido y evidencia |
|---|---|
| [3.1 · LSTM con Don Quijote](Entregable%203.1%20-%20LSTM%20Don%20Quijote.ipynb) | Generación carácter a carácter. Corrida de diez épocas con cuatro temperaturas por época. Comparación controlada de RNN simple y LSTM y del efecto de épocas, tasa de aprendizaje y tamaño del lote. Incluye pérdida, accuracy, precisión, recall y F1 macro. |
| [3.2 · Transformer con DailyDialog](Entregable%203.2%20-%20Transformer%20DailyDialog.ipynb) | Encoder-decoder con atención multicabezal. Compara dos y cuatro cabezas y una línea base. Incluye BLEU, ROUGE-L, ejemplos, limitaciones y una comparación técnica con la LSTM. |

## Reproducir en Google Colab

1. Descarga los dos archivos `.ipynb` y súbelos a Colab desde **Archivo → Subir cuaderno**.
2. Descarga los datos desde el [foro oficial](https://campusvirtual.duoc.cl/ultra/courses/_744361_1/discussion/_94494981_1?view=discussions). Sube `Don Quijote de la Mancha.txt` a la sesión del 3.1 y `dataset 3ra evaluacion.zip` a la sesión del 3.2. Conserva los nombres y deja el ZIP comprimido.
3. Si faltan dependencias, usa el comando de instalación que figura al inicio de cada cuaderno. Ejecuta las celdas en orden. Las salidas guardadas permiten consultar los resultados antes de volver a entrenar.

## Entrega y presentación

El [envío oficial en AVA](https://campusvirtual.duoc.cl/ultra/courses/_744361_1/assessment/_92593189_1/overview?courseId=_744361_1) corresponde a los dos archivos `.ipynb`. Para la exposición de hasta diez minutos, los mismos cuadernos sirven para mostrar las arquitecturas, justificar la configuración elegida e interpretar las tablas y ejemplos.
