# Tutorial: ejecución de los notebooks

Cada etapa del proyecto tiene un notebook de Google Colab **autocontenido**: descarga los datos, escribe el código que
necesita y genera sus figuras y tablas. No hace falta instalar nada en tu ordenador.

## Índice

1. [Abrir un notebook en Colab](#1-abrir-un-notebook-en-colab)
2. [Credenciales de Kaggle](#2-credenciales-de-kaggle)
3. [Activar la GPU](#3-activar-la-gpu)
4. [Ejecutar y descargar los resultados](#4-ejecutar-y-descargar-los-resultados)
5. [Qué hace cada notebook](#5-qué-hace-cada-notebook)
6. [Problemas frecuentes](#6-problemas-frecuentes)

---

## 1. Abrir un notebook en Colab

Pulsa el botón **Open in Colab** de la etapa que quieras en la [tabla del README](../README.md#las-cinco-etapas-del-proyecto).
Como alternativa, descarga el archivo `.ipynb` de la carpeta `notebooks/semanaN/` y súbelo a
[colab.research.google.com](https://colab.research.google.com) con **Archivo → Subir cuaderno**.

## 2. Credenciales de Kaggle

Los notebooks de las semanas 2 a 5 descargan el
[Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset) desde Kaggle, así que
necesitan tu usuario y tu clave de la API de Kaggle. **Nunca escribas la clave en el código:** se guarda en los *Secrets* de Colab.

1. En [kaggle.com](https://www.kaggle.com), entra en tu perfil → **Settings** → sección **API** → **Create New Token**. Se descarga
   un archivo `kaggle.json` con tu `username` y tu `key`.
2. En Colab, abre el panel de **Secrets** (icono de la llave, a la izquierda).
3. Añade dos secretos y activa el acceso del notebook a ambos:

   | Nombre | Valor |
   |---|---|
   | `KAGGLE_USERNAME` | tu usuario (campo `username` de `kaggle.json`) |
   | `KAGGLE_KEY` | tu clave (campo `key` de `kaggle.json`) |

Los secretos se guardan en tu cuenta de Google y sirven para todos tus notebooks.

## 3. Activar la GPU

Los notebooks de las semanas 2 a 5 entrenan redes neuronales y necesitan GPU:
**Entorno de ejecución → Cambiar tipo de entorno de ejecución → GPU (T4)**. Una L4 es más rápida si tienes Colab Pro. El
notebook de la semana 1 no necesita GPU.

## 4. Ejecutar y descargar los resultados

1. **Entorno de ejecución → Ejecutar todas.**
2. Cada notebook guarda sus resultados en una carpeta `resultados_semanaN/` y, en su última celda, descarga un `.zip` con las
   figuras y tablas.
3. **Si Colab se desconecta a mitad** (semanas 2 y 4), vuelve a ejecutar todo: los entrenamientos terminados se leen de
   `resultados_semanaN/` y no se repiten. Para que sobrevivan aunque se reinicie el entorno, pon `USAR_DRIVE = True` en la
   primera celda de código; los resultados se guardarán en tu Google Drive.

## 5. Qué hace cada notebook

| Semana | Objetivo | Qué genera | GPU | Tiempo aprox. |
|---|---|---|---|---|
| **1** | Implementar 7 optimizadores, validarlos contra PyTorch y compararlos en funciones de prueba 2D | Tabla de validación y trayectorias en Rosenbrock y en una cuadrática | No | 2 min |
| **2** | Comparar los 7 optimizadores entrenando una ResNet-18 desde cero, con la tasa elegida por *LR range test* y 3 semillas | Curva del *LR range test*, curvas de aprendizaje y tabla de media ± desviación | Sí | 20–40 min |
| **3** | Problema convexo: regresión logística sobre características de una ResNet-50 congelada, resuelta con GD, gradiente conjugado, L-BFGS y Newton | Curvas de convergencia, tasas empíricas frente a teóricas y tabla de Newton | Sí (solo para extraer características) | 5–10 min |
| **4** | Programaciones de η, búsqueda aleatoria frente a TPE (Optuna) y análisis de falsos negativos | Curvas por programación, "mejor valor frente a número de pruebas", umbral de decisión | Sí | 25–35 min |
| **5** | Entrenar los modelos finales, compararlos y abrir la aplicación web | Comparación de modelos, matrices de confusión, los dos `.pth` y el enlace de la app | Sí | 30–40 min |

Los resultados de la ejecución usada en los informes están en `notebooks/semanaN/resultados/`. Al volver a ejecutar, los
números pueden variar ligeramente porque algunas operaciones de la GPU no son totalmente deterministas.

## 6. Problemas frecuentes

| Problema | Solución |
|---|---|
| `No se pudieron leer los Secrets de Kaggle` o error 401 al descargar | Revisa que los secretos se llamen exactamente `KAGGLE_USERNAME` y `KAGGLE_KEY` y que el notebook tenga acceso a ellos. |
| `AVISO: sin GPU el notebook tardará horas` | Activa la GPU (paso 3) y vuelve a ejecutar todo. |
| Subrayado amarillo en `import optimizadores` | Es solo un aviso del editor: el archivo se crea al ejecutar la celda anterior. No es un error. |
| Las barras de descarga del final se quedan a medias | Es un fallo visual de Colab; comprueba la carpeta de descargas del navegador. Los archivos también están en el panel de archivos de Colab. |
| Colab se desconectó durante el entrenamiento | Vuelve a ejecutar todo; los resultados terminados se reutilizan (ver sección 4). |
