# Tutorial: instalación y uso de la aplicación

La aplicación permite subir una resonancia magnética cerebral y ver, lado a lado, la predicción de dos modelos:

| Modelo | Cómo se entrenó | Exactitud en prueba |
|---|---|---|
| **ResNet-50 preentrenada** | Pesos de ImageNet ajustados a las resonancias (*transfer learning*) | 95.81 % |
| **ResNet-18 desde cero** | Sin preentrenar, con nuestro optimizador con momento y la mejor configuración encontrada con optimización bayesiana (TPE) | 92.88 % |

> ⚠️ Proyecto académico. **No es una herramienta de diagnóstico médico.** Los modelos solo conocen las cuatro clases del
> conjunto de datos y siempre responden una de ellas, aunque la imagen no sea una resonancia.

## Índice

1. [Cómo funciona por dentro](#1-cómo-funciona-por-dentro)
2. [Los archivos de los modelos](#2-los-archivos-de-los-modelos)
3. [Opción A: Google Colab (recomendada)](#3-opción-a-google-colab-recomendada)
4. [Opción B: en tu ordenador](#4-opción-b-en-tu-ordenador)
5. [Opción C: Hugging Face Spaces (enlace permanente)](#5-opción-c-hugging-face-spaces-enlace-permanente)
6. [Cómo usar la aplicación](#6-cómo-usar-la-aplicación)
7. [Problemas frecuentes](#7-problemas-frecuentes)

---

## 1. Cómo funciona por dentro

```
                    ┌─ Preprocesado: color, 224×224 ─→ ResNet-50 preentrenada ─→ TTA ─┐
Resonancia subida ──┤                                                                   ├─→ ¿Coinciden? ¿Confianza ≥ 70 %?
                    └─ Preprocesado: gris, 128×128  ─→ ResNet-18 desde cero  ─→ TTA ─┘
```

- **Herramientas:** Python, [PyTorch](https://pytorch.org) para los modelos y [Gradio](https://www.gradio.app) para la interfaz web.
- **Preprocesado:** cada modelo recibe la imagen exactamente como fue entrenado. La ResNet-50 la recibe en color a 224 × 224 con
  la normalización de ImageNet; la ResNet-18, en escala de grises a 128 × 128 con la normalización de su conjunto de entrenamiento.
- **TTA (*Test-Time Augmentation*):** cada modelo predice sobre la imagen original y sobre su volteo horizontal, y se promedian
  las probabilidades. La predicción es así más estable.
- **Comparación:** la aplicación indica si los dos modelos coinciden y avisa si no lo hacen o si alguna confianza es menor del 70 %.
  En el conjunto de prueba, cuando los dos coinciden (95 % de las imágenes) aciertan el 97.5 %, así que una discrepancia señala
  un caso difícil que conviene revisar.

Todo el código está en [`app/app.py`](../app/app.py).

## 2. Los archivos de los modelos

La aplicación necesita dos archivos de pesos, que **no están en el repositorio** por su tamaño:

| Archivo | Tamaño | Modelo |
|---|---|---|
| `brain_tumor_resnet50.pth` | ≈ 95 MB | ResNet-50 preentrenada |
| `modelo_desde_cero.pth` | ≈ 45 MB | ResNet-18 desde cero |

Se generan ejecutando el notebook de la semana 5 ([`notebooks/semana5/Semana5_Colab.ipynb`](../notebooks/semana5/Semana5_Colab.ipynb)),
que los entrena y los descarga al final. Si solo tienes uno de los dos, la aplicación funciona con ese modelo.

## 3. Opción A: Google Colab (recomendada)

No hace falta instalar nada. El notebook de la semana 5 entrena los dos modelos y abre la aplicación en su última celda.

1. Abre el notebook en Colab:
   [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabriel73-art/clasificacion-tumores-optimizacion/blob/main/notebooks/semana5/Semana5_Colab.ipynb)
2. Activa la GPU: **Entorno de ejecución → Cambiar tipo de entorno de ejecución → GPU (T4)**.
3. Configura tus credenciales de Kaggle para descargar el conjunto de datos
   ([ver cómo](tutorial_notebooks.md#2-credenciales-de-kaggle)).
4. **Entorno de ejecución → Ejecutar todas.** Tarda unos 30–40 minutos, casi todo en entrenar la ResNet-50.
5. En la última celda aparece un enlace como `https://xxxxxxxx.gradio.live`. Ábrelo en cualquier navegador, incluso desde el
   móvil. El enlace funciona mientras el entorno de Colab siga activo (hasta 72 horas).

**Si ya tienes los archivos `.pth`**, no necesitas reentrenar. Abre un notebook nuevo en Colab, sube `app/app.py` y los dos
`.pth` con el panel de archivos (icono de carpeta, a la izquierda), y ejecuta:

```python
!pip install -q gradio
!python app.py
```

## 4. Opción B: en tu ordenador

Necesitas **Python 3.10 o superior**. Funciona sin GPU, solo un poco más lenta.

```bash
# 1. Descargar el código
git clone https://github.com/gabriel73-art/clasificacion-tumores-optimizacion.git
cd clasificacion-tumores-optimizacion/app

# 2. Crear un entorno virtual (recomendado)
python -m venv venv
source venv/bin/activate          # En Windows: venv\Scripts\activate

# 3. Instalar las dependencias
pip install -r requirements.txt

# 4. Copiar aquí los modelos: brain_tumor_resnet50.pth y modelo_desde_cero.pth

# 5. Lanzar la aplicación
python app.py
```

Abre **http://127.0.0.1:7860** en el navegador. Si los modelos están en otra carpeta, indica su ruta con variables de entorno:

```bash
MODEL_RESNET50=/ruta/brain_tumor_resnet50.pth MODEL_DESDE_CERO=/ruta/modelo_desde_cero.pth python app.py
```

## 5. Opción C: Hugging Face Spaces (enlace permanente)

Para tener la aplicación siempre disponible en internet, gratis:

1. Crea una cuenta en [huggingface.co](https://huggingface.co) y pulsa **New → Space**.
2. Elige un nombre y el SDK **Gradio**. Como hardware, la app funciona tanto con **CPU basic** como con **ZeroGPU**
   (la GPU compartida gratuita): `app.py` ya marca la función de predicción con `@spaces.GPU`, como exige ZeroGPU.
3. En la pestaña **Files** del Space, sube `app/app.py`, `app/requirements.txt` y los dos archivos `.pth`.
4. El Space se construye solo en unos minutos y queda disponible en `https://huggingface.co/spaces/<usuario>/<nombre>`.

## 6. Cómo usar la aplicación

![La aplicación web clasificando una resonancia](img/app_funcionando.png)

1. **Sube la resonancia.** Haz clic en el recuadro *Resonancia magnética* o arrastra la imagen (JPG o PNG de un corte 2D del cerebro).
   También puedes pegarla desde el portapapeles con el icono inferior.
2. **Pulsa «Clasificar».**
3. **Lee las predicciones.** A la derecha aparece un panel por modelo, con la clase más probable en grande y las probabilidades
   de las cuatro clases debajo.
4. **Lee el resumen** que aparece debajo de los botones:
   - ✅ **Los dos modelos coinciden.** La predicción es fiable en la mayoría de los casos (97.5 % de acierto en el conjunto de prueba).
   - ⚠️ **Los modelos no coinciden.** Es un caso difícil; en la práctica, debería revisarlo un especialista.
   - ⚠️ **Confianza baja.** Algún modelo asigna menos del 70 % a su clase más probable.
5. Para probar otra imagen, pulsa **«Limpiar»**.

En el ejemplo de la imagen, ante una resonancia con un tumor de hipófisis, la ResNet-50 asigna un 92.9 % y la ResNet-18 un
99.9 % a esa clase: los dos modelos coinciden.

**Dónde conseguir imágenes de prueba:** en la carpeta `Testing` del
[Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset), que tiene una subcarpeta por clase.

## 7. Problemas frecuentes

| Problema | Solución |
|---|---|
| `FileNotFoundError: No se encontró ningún modelo` | Los `.pth` no están junto a `app.py`. Cópialos ahí o usa `MODEL_RESNET50` y `MODEL_DESDE_CERO`. |
| Solo aparece la predicción de un modelo | Falta uno de los dos `.pth`; la app funciona con el que encuentre. |
| El enlace `gradio.live` ya no funciona | El entorno de Colab se cerró. Vuelve a ejecutar la última celda del notebook para obtener un enlace nuevo. |
| La celda de la app no termina nunca | Es normal: queda ejecutándose mientras la app está abierta. Para cerrarla, pulsa el botón de detener de la celda. |
| `No @spaces.GPU function detected` | El Space usa ZeroGPU con una versión antigua de `app.py`. Sube el `app.py` actual de este repositorio. |
| `ModuleNotFoundError: gradio` | Ejecuta `pip install -r requirements.txt` (o `!pip install -q gradio` en Colab). |
