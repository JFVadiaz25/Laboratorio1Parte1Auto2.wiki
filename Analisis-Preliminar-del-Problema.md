# Welcome to the Laboratorio1Parte1Auto2 wiki!

<h1>Laboratorio 1 Parte 1 Automatización 2<h1>
<h2>Machine Learning y Deep Learning<h2>

<h3>Predict Calorie Expenditure<h3>
Dataset: https://www.kaggle.com/datasets/adilshamim8/predict-calorie-expenditure

**1. Análisis preliminar del problema**

Para el dataset seleccionado:

*a. Determine si se trata de un problema de clasificación o regresión.*
Justifique su respuesta e indique claramente el target (variable
objetivo).

El Modelo predictivo que se busca crear con este dataset es del tipo regresión. Esto debido a que los valores que toma su target (variable objetivo) "Calories" son números reales, y lo que se busca predecir es un número real que indique la cantidad de calorias quemadas a partir de caracteristicas biometricas y relacionadas con la actividad física.

*b. Clasifique las características en tipos de variables (numéricas,categóricas, binarias, ordinales, etc.).*

Tenemos 8 caracteristicas las cuales 7 numericas y 1 categórica:

|**Númericas**|**Categóricas**|
|---|---|
|id, Age, Height, Weight, Duration, Heart_Rate, Body_Temp|Sex|

*c. Investigue y explique el protocolo de adquisición y/o generación de datos que siguieron los investigadores.*

El dataset fue generado sintéticamente a partir de datos reales de calorías quemadas, usando un modelo de deep learning como generador de datos artificiales, con modificaciones estadísticas deliberadas para evitar el sobreajuste a las soluciones conocidas.


 