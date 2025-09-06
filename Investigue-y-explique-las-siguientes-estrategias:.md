#  Investigue y explique las siguientes estrategias

1. K-Fold Cross Validation

Consiste en dividir el dataset en K partes (folds) del mismo tamaño. En cada iteración, se usa K-1 folds para entrenar y 1 fold para validar. Se repite el proceso K veces, cambiando el fold de validación. Al final, se promedian las métricas (MAE, RMSE, R², etc.).

Ventaja: usa todos los datos para entrenar y validar en algún momento, reduciendo el sesgo de dividir solo una vez en train/val/test.

Desventaja: requiere entrenar el modelo K veces, más lento con datasets grandes.

2. Leave-One-Out Cross Validation (LOOCV)

Es un caso especial de K-Fold, donde K = N (número de muestras). En cada iteración se deja 1 muestra como validación y se entrena con todas las demás. Se repite tantas veces como muestras existan.

Ventaja: máxima eficiencia en uso de datos (cada muestra se valida una vez).

Desventaja: muy costoso computacionalmente, con datasets grandes es inviable.

**Responda:**

*¿Son aplicables estas estrategias al dataset elegido?*

K-Fold: sí se puede usar pero con cuidado de usar K bajos y limitando la complejidad de los modelos, por ejemplo, en RandomForest usar pocos árboles.

LOOCV: No es aplicable, porque implicaría entrenar 750,000 modelos, lo cual es ineficiente, por no imposible por tema de memoria y tiempo.

*¿Qué beneficios tendrían frente al esquema de validación tradicional (train/val/test)?*

El train/val/test es fácil de implementar y rápido, pero la métrica depende de una sola división,que puede ser sesgada si los datos no están bien distribuidos.
Por otro lado K-Fold da una estimación más robusta del desempeño real del modelo, tambien reduce el riesgo de que los resultados dependan de la suerte en la división y es útil para ajuste de hiperparámetros damdp métricas más confiables para elegir un mejor modelo, aunque con más coste computacional.

LOOCV es ideal para datasets muy pequeños maximizando el uso de todos los datos, pero no es factible en este caso por el tamaño del dataset.
