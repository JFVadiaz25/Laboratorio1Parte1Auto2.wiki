#  Análisis exploratorio de datos (EDA)
Se presentara algunas gráficas importantes del EDA aplicado en el Notebook:

|Nombre de la columna|	Descripción|
|--------------------|-------------|
|id | Identificador único para cada observación del conjunto de entrenamiento. Se utiliza con fines de indexación y referencia.|
|Sex |	Sexo biológico del individuo (p. ej., masculino o femenino). Influye en la tasa metabólica y el consumo de calorías.|
|Age |	Edad del individuo en años. La tasa metabólica generalmente disminuye con la edad, lo que afecta el gasto energético.|
|Height	| Altura del individuo en centímetros. Contribuye a métricas de composición corporal como el IMC.|
|Weight |	Peso del individuo en kilogramos. Un factor clave en la cantidad de energía quemada durante la actividad.|
|Duration | Duración de la actividad física o ejercicio en minutos. Una duración más prolongada suele resultar en un mayor consumo de calorías.|
|Heart_Rate |	Frecuencia cardíaca durante la actividad en pulsaciones por minuto (PPM). Indica la intensidad del ejercicio, que se correlaciona directamente con el gasto energético.|
|Body_Temp	| Temperatura corporal durante la actividad en grados Celsius. Refleja el esfuerzo fisiológico y la actividad termogénica.|
|Calories (Target) | Número total de calorías quemadas durante la sesión de actividad. Este es el valor que el modelo busca predecir.|


## Distribucion de Datos

<img width="1489" height="1489" alt="output" src="https://github.com/user-attachments/assets/b025284b-0cd7-4251-aee9-645b3bd227e7" />


Con ayuda de histogramas podemos ver la distibución de las variables númericas, e identificar desbalaceos, outliner, categorias raras o si los valores tienen sesgos a la derecha o izquierda.

Los patrones en la población estudiado tambien se hacen evidentes con ayuda de las gráficas, por ejmplo de hay más personas jovenes o el rango promedio de altura.

## Correlación de variables

<img width="830" height="747" alt="2" src="https://github.com/user-attachments/assets/21b85ef9-11cf-41e4-9f46-567d01e45dd2" />


Con ayuda de un mapa de calor graficamos la matriz de correlación entre las variables, de esta podemos obtener información sobre que caracteristicas ayudan al modelo a una mejor predicción, siendo aquellas que tiene una correlación cercana a 1 con el target en nuestro caso Calories. Las 3 caracteristicas que demuestran mayor relacion con la variable objetivo son Duration, Heart_Rate y Body_Temp, cosa que tambien entre ellas guardan una alta correlación, al ser tan pocas caractersiticas y sumado a que se usaran modelos que son robustos a la colinealidad (árboles, random forest, redes neuronales) no se reduciran ni eliminaran.

## Relación entre variables predictoras y el target

<img width="1488" height="1489" alt="3" src="https://github.com/user-attachments/assets/de6b7d82-e220-427f-a678-13a636a47c69" />


Con scaterplot podemos observar que tipo de correlación tienen las caracteristicas con el target, por ejemplo con Duration y Heart_Rate se observa una proporcionalidad directa con Calories, y terminamos de confirmar que id no aporta nada al modelo, por lo que se eliminara en el procesamiento.