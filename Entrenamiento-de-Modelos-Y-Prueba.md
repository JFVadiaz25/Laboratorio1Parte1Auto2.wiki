# **Entrenamiento de modelos**

### KNN
Se usa una pipeline para KNN con la siguente configuración:

<img width="501" height="278" alt="{3AEF8C34-AF95-45FC-89D0-BA8AD7A69920}" src="https://github.com/user-attachments/assets/058c2de5-b195-4068-b899-1df1bae9a379" />

### Ramdom Forest
Se usa una pipeline para Ramdom Forest con la siguente configuración:

<img width="494" height="272" alt="{4F775BBC-4538-42A3-9729-B7BB1D3BE5B9}" src="https://github.com/user-attachments/assets/e187f2cc-de29-429b-8745-6cfd101b781f" />

### DNN
Se usa una pipeline para DNN con la siguente configuración:

<img width="494" height="273" alt="{8D8E8433-B034-4EF2-9B95-07323E2472DA}" src="https://github.com/user-attachments/assets/afa9a625-d49c-4860-bfbd-d8448270a485" />

## Cada modelo fue probado 3 veces para ajustar hiperparametros

<img width="426" height="501" alt="{E0FE5FF2-21D8-4C92-9397-0E20F77F7D6E}" src="https://github.com/user-attachments/assets/32ac848e-bdcb-4f02-83b3-2b0bcfd00a2e" />

## Evaluación de Modelos
Con los hiperparmetros 8 vecinos para KNN, 20 arboles para Random Forest y 20 epocas para DNN.

<img width="435" height="206" alt="{688C5C1A-35BF-4799-87C5-F392D7CACBE1}" src="https://github.com/user-attachments/assets/cbf7170c-6059-4ca7-85c9-058e4ff11970" />

## **Responda:**

▪ ¿Cuál modelo tuvo mejor desempeño?

DNN Tiene el menor error en validación y test (MAE ≈ 2.18, RMSE ≈ 3.62). Mantiene un R² ≈ 0.9966 en los tres conjuntos → el modelo capta muy bien la relación entre features y target. No muestra diferencias grandes entre train/val/test, no hay overfitting fuerte.

KNN fue consistente en train/val/test. Sin embargo, los errores son mayores que en DNN.

▪ ¿Alguno presentó overfitting o underfitting? ¿Cómo lo detectó?

En entrenamiento es casi perfecto (R² = 0.9992), pero cae en validación/test. Esto indica que memorizó demasiado los datos de entrenamiento overfitting.

▪ ¿Cuál seleccionaría para producción y por qué? 

Seleccionaría el modelo DNN, porque tiene el mejor equilibrio entre precisión y generalización. Sus resultados son consistentes en los tres conjuntos de datos.Minimiza el riesgo de overfitting al mantener errores bajos y estables.

# Prueba con muestra artificial

<img width="591" height="349" alt="{A1EE63BF-F4CE-4830-83D6-F85C41AC6BA7}" src="https://github.com/user-attachments/assets/188f0bd0-63e4-4104-a826-784df53f646a" />


Genere una muestra artificial (nueva) con características inventadas, ingrésela al modelo seleccionado y analice la predicción.

Explique:

¿El resultado tiene sentido?

Para una persona de 25 años, 65 kg, con una duración corta (20 min), frecuencia cardíaca de 94 lpm y temperatura corporal moderadamente elevada (38.5 °C), un gasto de ~80 kcal es realista.
No es ni muy bajo (porque sí hay actividad física), ni extremadamente alto (porque el tiempo y la intensidad son relativamente bajos).
Y al comparar con las graficas de las variables más correlacionadas el resultado tiene sentido.

¿Qué pasaría si modificara una o más variables de la muestra?

Si aumentamos la Duration de 20 a el modelo debería aumentar la predicción.
Si incrementamos el Heart_Rate a 140 lpm el gasto calórico también subiría, reflejando mayor intensidad.
La diferencia depende si la variable tiene mucha o poca correlación con el target.