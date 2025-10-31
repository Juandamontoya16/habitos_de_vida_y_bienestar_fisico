# Aprendizaje No Supervisado - hábitos de vida y bienestar físico


### Autor: Juan David Montoya  

---

##  Descripción del dataset

El conjunto de datos utilizado se titula “Health and Lifestyle Data for Regression”, disponible públicamente en [Kaggle](https://www.kaggle.com/datasets/sidharth178/health-and-lifestyle-data-for-regression).  
Contiene información sobre hábitos de vida y bienestar físico de diferentes individuos. Las variables incluyen factores como edad, ejercicio, dieta, sueño, consumo de alcohol y tabaco, entre otros.  
El objetivo del análisis es identificar posibles patrones y agrupamientos dentro de los datos mediante técnicas de aprendizaje no supervisado, como PCA y K-Means.

---

##  Variables incluidas

| Variable              | Descripción                                           | Tipo      |
|-----------------------|-------------------------------------------------------|-----------|
| **Age**               | Edad del individuo (en años)                          | Numérica  |
| **BMI**               | Índice de masa corporal (kg/m²)                       | Numérica  |
| **Exercise_Frequency**| Frecuencia de ejercicio semanal (días/semana)         | Numérica  |
| **Diet_Quality**      | Puntuación de calidad de la dieta (escala 1–10)       | Numérica  |
| **Sleep_Hours**       | Promedio de horas de sueño por día                    | Numérica  |
| **Smoking_Status**    | Nivel de consumo de tabaco (escala 0–10)              | Numérica  |
| **Alcohol_Consumption**| Nivel de consumo de alcohol (escala 0–10)             | Numérica  |
| **Health_Score**      | Puntuación general de salud (escala 0–100)            | Numérica  |

---

##  Descripción del trabajo realizado

1. Selección del dataset:  
   Se utilizó un conjunto de datos limpio y exclusivamente numérico, cumpliendo con los requerimientos del trabajo (5–10 variables).

2. Estandarización:
   Todas las variables fueron escaladas mediante `StandardScaler` para evitar sesgos por diferencias de magnitud.

3. Análisis PCA: 
   Se aplicó Análisis de Componentes Principales (PCA), generando un *scree plot* que muestra la proporción de varianza explicada por cada componente.  
   Las dos primeras componentes capturan la mayor parte de la información y fueron usadas para proyectar los datos en un plano bidimensional.

4. Visualización de patrones:  
   Se realizó un diagrama de dispersión con las dos primeras componentes principales para observar visualmente posibles agrupamientos naturales.

5. Selección de variables:  
   Se aplicó un análisis de correlación y un modelo Random Forest para identificar las variables con mayor relevancia sobre Health_Score.  
   Las menos significativas fueron eliminadas.

6. K-Means: 
   Se aplicó el algoritmo K-Means sobre tres versiones del dataset:
   - Dataset original  
   - Dataset reducido a 2 componentes mediante PCA  
   - Dataset tras la selección de variables  

   En cada caso se probaron distintos valores de K (2 a 6), evaluando los resultados con el método del codo y el Silhouette Score.

---

##  Principales hallazgos

- El PCA mejoró la separación entre grupos, obteniendo el *Silhouette Score* más alto (~0.39) con K = 2.  
- El dataset original mostró una estructura menos definida, con *Silhouette Score* más bajo (~0.15).  
- La selección de variables no mejoró sustancialmente la calidad del agrupamiento (*Silhouette Score* ≈ 0.13).  
- En general, el número óptimo de clusters fue K = 2, indicando la existencia de dos grupos principales en los datos.  
- Se concluye que el PCA fue el método más efectivo para representar y agrupar los datos de forma interpretable.


