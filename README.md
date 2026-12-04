# Algoritmos de optimización para entrenar redes neuronales en la clasificación de tumores cerebrales en MRI

**Proyecto final – MEMAD** · Gabriel Monteagudo (326056195) · CUCEI, Universidad de Guadalajara · Diciembre de 2026

Este proyecto usa la clasificación de resonancias magnéticas cerebrales en cuatro clases (**glioma, meningioma, tumor de
hipófisis y sin tumor**) como caso de estudio para analizar **algoritmos de optimización**. Se implementaron desde cero
once algoritmos, se compararon entrenando una red convolucional sin preentrenar y en un problema convexo, se estudiaron la
programación de la tasa de aprendizaje y la optimización bayesiana de hiperparámetros, y el modelo final se integró en
una **aplicación web** que compara dos modelos.

[![Probar la app en Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Probar%20la%20app-Hugging%20Face-yellow)](https://huggingface.co/spaces/gmartinez96/ProyectoFinal)

![La aplicación web clasificando una resonancia](docs/img/app_funcionando.png)

---

## Contenido

- [Resultados principales](#resultados-principales)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Probar la aplicación](#probar-la-aplicación)
- [Tutoriales](#tutoriales)
- [Las cinco etapas del proyecto](#las-cinco-etapas-del-proyecto)
- [Entregas semanales](#entregas-semanales)

---

## Resultados principales

| | Resultado |
|---|---|
| **Implementación propia** | 7 optimizadores (SGD, Momento, Nesterov, Adagrad, RMSprop, Adam, AdamW) idénticos a PyTorch hasta el error de redondeo (≤ 1.8 × 10⁻¹⁶) |
| **El optimizador importa** | Hasta **15.7 puntos** de diferencia entrenando una ResNet-18 desde cero (Adagrad 91.35 % frente a SGD 75.67 %) |
| **La teoría se cumple** | En el caso convexo, la tasa medida del descenso de gradiente fue **0.9977** frente a **0.9980** teórica; Newton convergió de forma cuadrática |
| **Programación de η** | La tasa escalonada redujo **7 veces** las oscilaciones de la validación |
| **Optimización bayesiana** | TPE superó a la búsqueda aleatoria con el mismo presupuesto y llevó la red desde cero al **93.15 %** |
| **Modelo final** | ResNet-18 desde cero **92.88 %** frente a ResNet-50 preentrenada **95.81 %**, con la mitad de parámetros y 9 veces más rápida |
| **Aplicación web** | Cuando los dos modelos coinciden (95 % de las imágenes), aciertan el **97.5 %** |

---

## Estructura del repositorio

```
├── app/                        Aplicación web (Gradio), publicada en Hugging Face Spaces
│   ├── app.py
│   └── requirements.txt
├── notebooks/                  Un notebook de Google Colab por etapa, con sus resultados
│   ├── semana1/                Optimizadores propios y funciones de prueba 2D
│   ├── semana2/                Comparación de optimizadores (ResNet-18 desde cero)
│   ├── semana3/                Caso convexo: GD, gradiente conjugado, L-BFGS y Newton
│   ├── semana4/                Programación de η, búsqueda de hiperparámetros, errores clínicos
│   └── semana5/                Modelos finales y comparación
├── modelo_referencia/
│   └── train_resnet50.py       ResNet-50 preentrenada (transfer learning)
├── entregas/                   Informes de las entregas semanales
└── docs/                       Tutoriales e imágenes
```

---

## Probar la aplicación

La aplicación está publicada en **Hugging Face Spaces** y se usa directamente desde el navegador, sin instalar nada:

### 👉 [https://huggingface.co/spaces/gmartinez96/ProyectoFinal](https://huggingface.co/spaces/gmartinez96/ProyectoFinal)

1. Abre el enlace (si el Space estaba inactivo, tarda unos segundos en despertar).
2. Sube una resonancia magnética cerebral y pulsa **Clasificar**.
3. Compara la predicción de los dos modelos. Más detalles en el [tutorial de la aplicación](docs/tutorial_app.md).

---

## Tutoriales

| Tutorial | Qué explica |
|---|---|
| [**Uso de la aplicación**](docs/tutorial_app.md) | Cómo funciona la app por dentro y cómo usarla paso a paso en Hugging Face |
| [**Ejecución de los notebooks**](docs/tutorial_notebooks.md) | Cómo abrir los notebooks en Colab, configurar Kaggle y la GPU, y qué genera cada uno |

---

## Las cinco etapas del proyecto

| Etapa | Qué se hace | Notebook | Duración aprox. |
|---|---|---|---|
| **1** | Implementación de 7 optimizadores, validación contra PyTorch y comparación en las funciones de Rosenbrock y una cuadrática mal condicionada | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabriel73-art/clasificacion-tumores-optimizacion/blob/main/notebooks/semana1/Semana1_Colab.ipynb) | 2 min, sin GPU |
| **2** | Los 7 optimizadores entrenando una ResNet-18 desde cero (*LR range test* + 3 semillas) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabriel73-art/clasificacion-tumores-optimizacion/blob/main/notebooks/semana2/Semana2_Colab.ipynb) | 20–40 min, GPU |
| **3** | Problema convexo (regresión logística sobre características de una ResNet-50 congelada): descenso de gradiente, gradiente conjugado, L-BFGS y Newton | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabriel73-art/clasificacion-tumores-optimizacion/blob/main/notebooks/semana3/Semana3_Colab.ipynb) | 5–10 min, GPU |
| **4** | Programación de la tasa de aprendizaje, búsqueda aleatoria frente a optimización bayesiana (TPE) y análisis de falsos negativos | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabriel73-art/clasificacion-tumores-optimizacion/blob/main/notebooks/semana4/Semana4_Colab.ipynb) | 25–35 min, GPU |
| **5** | Modelo final desde cero, ResNet-50 preentrenada y comparación de los dos modelos | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabriel73-art/clasificacion-tumores-optimizacion/blob/main/notebooks/semana5/Semana5_Colab.ipynb) | 30–40 min, GPU |

Cada carpeta `notebooks/semanaN/resultados/` contiene las figuras y tablas de la ejecución usada en los informes.

<table>
<tr>
<td width="50%"><img src="notebooks/semana2/resultados/curvas_optimizadores.png"><br><sub>Etapa 2 · Curvas de aprendizaje de los 7 optimizadores</sub></td>
<td width="50%"><img src="notebooks/semana3/resultados/convergencia.png"><br><sub>Etapa 3 · Convergencia de GD, CG, L-BFGS y Newton</sub></td>
</tr>
<tr>
<td><img src="notebooks/semana4/resultados/hpo_mejor_valor.png"><br><sub>Etapa 4 · Búsqueda aleatoria frente a TPE</sub></td>
<td><img src="notebooks/semana5/resultados/matrices_confusion.png"><br><sub>Etapa 5 · Matrices de confusión de los dos modelos finales</sub></td>
</tr>
</table>

---

## Entregas semanales

| Documento | Archivo |
|---|---|
| Entrega I – Cronograma, ingredientes y avance | [PDF](entregas/Entrega_I_Proyecto_MEMAD.pdf) |
| Entrega II – Comparación de optimizadores | [PDF](entregas/Entrega_II_Proyecto_MEMAD.pdf) |
| Entrega III – Caso convexo | [PDF](entregas/Entrega_III_Proyecto_MEMAD.pdf) |
| Entrega IV – Programación de η e hiperparámetros | [PDF](entregas/Entrega_IV_Proyecto_MEMAD.pdf) |

> ⚠️ Proyecto académico. Los modelos **no son una herramienta de diagnóstico médico**.
