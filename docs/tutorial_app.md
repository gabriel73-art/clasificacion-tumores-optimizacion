# Tutorial: uso de la aplicación

La aplicación está publicada en **Hugging Face Spaces** y se usa directamente desde el navegador (ordenador, tableta o
móvil), sin instalar nada:

### 👉 https://huggingface.co/spaces/gmartinez96/ProyectoFinal

Permite subir una resonancia magnética cerebral y ver, lado a lado, la predicción de dos modelos:

| Modelo | Cómo se entrenó | Exactitud en prueba |
|---|---|---|
| **ResNet-50 preentrenada** | Pesos de ImageNet ajustados a las resonancias (*transfer learning*) | 95.81 % |
| **ResNet-18 desde cero** | Sin preentrenar, con nuestro optimizador con momento y la mejor configuración encontrada con optimización bayesiana (TPE) | 92.88 % |

> ⚠️ Proyecto académico. **No es una herramienta de diagnóstico médico.** Los modelos solo conocen las cuatro clases del
> conjunto de datos y siempre responden una de ellas, aunque la imagen no sea una resonancia.

## Índice

1. [Cómo usar la aplicación](#1-cómo-usar-la-aplicación)
2. [Cómo funciona por dentro](#2-cómo-funciona-por-dentro)
3. [Dónde conseguir imágenes de prueba](#3-dónde-conseguir-imágenes-de-prueba)
4. [Problemas frecuentes](#4-problemas-frecuentes)

---

## 1. Cómo usar la aplicación

![La aplicación web clasificando una resonancia](img/app_funcionando.png)

1. **Abre el enlace** de la aplicación. Si nadie la ha usado en un tiempo, Hugging Face la "despierta" y tarda unos segundos
   en cargar.
2. **Sube la resonancia.** Haz clic en el recuadro *Resonancia magnética* o arrastra la imagen (JPG o PNG de un corte 2D del
   cerebro). También puedes pegarla desde el portapapeles con el icono inferior.
3. **Pulsa «Clasificar».**
4. **Lee las predicciones.** A la derecha aparece un panel por modelo, con la clase más probable en grande y las probabilidades
   de las cuatro clases debajo.
5. **Lee el resumen** que aparece debajo de los botones:
   - ✅ **Los dos modelos coinciden.** La predicción es fiable en la mayoría de los casos (97.5 % de acierto en el conjunto de prueba).
   - ⚠️ **Los modelos no coinciden.** Es un caso difícil; en la práctica, debería revisarlo un especialista.
   - ⚠️ **Confianza baja.** Algún modelo asigna menos del 70 % a su clase más probable.
6. Para probar otra imagen, pulsa **«Limpiar»**.

En el ejemplo de la imagen, ante una resonancia con un tumor de hipófisis, la ResNet-50 asigna un 92.9 % y la ResNet-18 un
99.9 % a esa clase: los dos modelos coinciden.

## 2. Cómo funciona por dentro

```
                    ┌─ Preprocesado: color, 224×224 ─→ ResNet-50 preentrenada ─→ TTA ─┐
Resonancia subida ──┤                                                                   ├─→ ¿Coinciden? ¿Confianza ≥ 70 %?
                    └─ Preprocesado: gris, 128×128  ─→ ResNet-18 desde cero  ─→ TTA ─┘
```

- **Herramientas:** Python, [PyTorch](https://pytorch.org) para los modelos, [Gradio](https://www.gradio.app) para la interfaz
  web y [Hugging Face Spaces](https://huggingface.co/spaces) para publicarla en internet.
- **Preprocesado:** cada modelo recibe la imagen exactamente como fue entrenado. La ResNet-50 la recibe en color a 224 × 224 con
  la normalización de ImageNet; la ResNet-18, en escala de grises a 128 × 128 con la normalización de su conjunto de entrenamiento.
- **TTA (*Test-Time Augmentation*):** cada modelo predice sobre la imagen original y sobre su volteo horizontal, y se promedian
  las probabilidades. La predicción es así más estable.
- **Comparación:** la aplicación indica si los dos modelos coinciden y avisa si no lo hacen o si alguna confianza es menor del 70 %.
  En el conjunto de prueba, cuando los dos coinciden (95 % de las imágenes) aciertan el 97.5 %, así que una discrepancia señala
  un caso difícil que conviene revisar.
- **Los modelos** se entrenaron con el notebook de la semana 5
  ([`notebooks/semana5/Semana5_Colab.ipynb`](../notebooks/semana5/Semana5_Colab.ipynb)). Sus pesos (`brain_tumor_resnet50.pth` y
  `modelo_desde_cero.pth`) están subidos al Space junto con el código.

Todo el código de la aplicación está en [`app/app.py`](../app/app.py).

## 3. Dónde conseguir imágenes de prueba

En la carpeta `Testing` del
[Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset), que tiene una subcarpeta por
clase (`glioma`, `meningioma`, `notumor`, `pituitary`). Para ver un caso difícil, prueba con varios gliomas: es la clase en la que
los modelos se equivocan más y en la que es más probable que no coincidan.

## 4. Problemas frecuentes

| Problema | Solución |
|---|---|
| La página tarda en cargar | El Space estaba dormido por inactividad; espera unos segundos a que despierte. |
| La primera clasificación tarda más que las siguientes | Es normal: Hugging Face asigna la GPU al recibir la primera petición. |
| Aparece un error de cuota de GPU | El Space usa la GPU compartida gratuita (ZeroGPU), que tiene un límite diario de uso. Espera un rato y vuelve a intentarlo. |
| La predicción no tiene sentido | Comprueba que la imagen sea una resonancia cerebral (corte 2D). Con cualquier otra imagen el modelo responde igualmente una de las cuatro clases. |
