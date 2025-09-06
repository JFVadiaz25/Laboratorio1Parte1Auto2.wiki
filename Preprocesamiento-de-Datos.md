# Preprocesamiento de Datos 

La base de datos cuenta con 750000 muestras por lo que el 70% de eso es suficiente para que el modelo no se sobreajuste, con un 15% de validación es más que suficiente para ajustar hiperparametros y 15% de prueba nos permite revisar si el modelo generaliza bien con bastantes variedad de datos nuevos.

### Preprocesor 
Se codifica una pipeline para el prosesamiento de los datos con las siguente estructura:

<img width="456" height="174" alt="{1ABB35A4-4F0E-43B2-ADA9-6AAB512964AF}" src="https://github.com/user-attachments/assets/de76fee1-bd0e-4566-8509-4b4fa8568559" />

Aunque no se presentaron datos faltantes por buena prectica se aplica al inicio de la pipeline, tanto para variables categoricas como númericas se hace un StandardScaler para poder usar KNN y no existan variables que influyan demas en los pesos y One Hot Encoder para poder codificar las categoricas.
