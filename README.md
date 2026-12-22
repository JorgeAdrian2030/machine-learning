
# Machine Learning

Repositorio académico de prácticas de Machine Learning y Deep Learning, utilizando Python, Scikit-learn y Google Colab.

## Producto 1: Modelo de regresión k-NN

### Objetivo

Implementar y evaluar un modelo de regresión k-NN para predecir la progresión de la diabetes, aplicando técnicas de preprocesamiento, selección de hiperparámetros y análisis del compromiso sesgo-varianza.

### Dataset

- Fuente: Diabetes de Scikit-learn.
- Registros: 442.
- Predictores: 10.
- Tipo de aprendizaje: supervisado.
- Tipo de tarea: regresión.

### Resultados obtenidos

| Modelo | MSE | RMSE | MAE | R² |
|---|---:|---:|---:|---:|
| Trivial (media) | 5936.615 | 77.049 | 68.397 | 0.000 |
| k-NN (k = 15) | 3067.567 | 55.386 | 45.804 | 0.483 |

El modelo k-NN obtuvo una reducción del MSE del 48.33 % respecto al modelo trivial.

### Acceso al notebook

[Visualizar notebook en GitHub](S01_Producto1_Plantilla.ipynb)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JorgeAdrian2030/machine-learning/blob/main/S01_Producto1_Plantilla.ipynb)

### Reproducibilidad

Para instalar las dependencias necesarias, ejecutar:

    pip install -r requirements.txt

### Herramientas utilizadas

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Google Colab
- GitHub

## Producto 2 — Estudio comparativo de modelos

Se realizó un estudio comparativo utilizando el dataset Diabetes de Scikit-learn, con 442 observaciones y 10 variables predictoras.

### Metodología
- Partición de entrenamiento (75 %) y prueba (25 %).
- Validación cruzada de 5 particiones.
- Análisis PCA y agrupamiento K-means.
- Comparación de ocho modelos de regresión.
- Métrica principal: RMSE.

### Resultados principales
El modelo Ridge obtuvo el menor RMSE medio en validación cruzada (56.118 ± 3.133), por lo que se recomienda como modelo para la Unidad III.

### Entregables
- [Notebook ejecutado](notebooks/Producto2_Estudio_comparativo.ipynb)
- [Tablas y gráficas](resultados/producto2/)
- [Informe final](informes/Producto2_Informe.docx)
