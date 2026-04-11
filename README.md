# Proyecto-Explorando factores de comportamiento en NovaRetail 

Análisis de comportamiento y abandono de clientes en retail mediante EDA y correlaciones.

## Descripción del proyecto

Este proyecto analiza el comportamiento de clientes en un entorno retail, explorando patrones de visitas, compras, inversión en publicidad e ingreso, así como su relación con el abandono (churn). El objetivo es generar insights accionables para mejorar la conversión y la retención.

## Objetivos

# Limpieza y preparación de datos

Se realizó un proceso de limpieza y transformación del dataset para asegurar la calidad y consistencia de la información:
-Corrección de tipos de datos (variables numéricas, categóricas y binarias)
-Conversión de variables relevantes a formato adecuado (category, int, float)
-Validación de valores en variables binarias (0 y 1)
-Revisión de valores nulos y consistencia de los datos
-Preparación de variables para análisis estadístico y visualización

# Segmentación de usuarios

Se realizó una segmentación básica de los clientes con el objetivo de identificar patrones de comportamiento y posibles diferencias en el abandono:
-Segmentación por nivel de actividad (visitas y compras)
-Identificación de clientes frecuentes vs. ocasionales
-Análisis de comportamiento según pertenencia al programa premium
-Evaluación de diferencias en abandono entre segmentos
-Comparación de comportamiento por tipo de dispositivo y región

# Identificación de patrones y outliers

Se analizaron las variables numéricas para detectar patrones de comportamiento y posibles valores atípicos que pudieran afectar el análisis:
-Uso de estadísticas descriptivas para identificar tendencias generales
-Visualización mediante boxplots para detectar outliers
-Identificación de distribuciones y dispersión de variables clave
-Detección de relaciones entre variables (visitas, compras, ingreso)
-Observación de patrones como el embudo de conversión (publicidad → visitas → compras → ingreso)

# Generación de insights estratégicos

A partir del análisis exploratorio y estadístico, se generaron insights orientados a la toma de decisiones de negocio:
-Identificación de un embudo de conversión (publicidad → visitas → compras → ingreso)
-Detección de oportunidades para mejorar la conversión de visitas a compras
-Evaluación del impacto del programa premium en la retención de clientes
-Identificación de baja capacidad explicativa de las variables actuales sobre el abandono
-Recomendación de incorporar variables de experiencia del cliente para entender mejor el churn

# Visualización y reporting

Se utilizaron visualizaciones como heatmaps, scatterplots y gráficos de barras para analizar datos y comunicar insights de forma clara y efectiva.
Se desarrollaron visualizaciones para facilitar la interpretación de los datos y comunicar los hallazgos de manera clara:
-Heatmap de correlación para identificar relaciones entre variables
-Scatterplots para analizar relaciones clave (visitas, compras, ingreso, publicidad)
-Boxplots para explorar distribuciones y detectar outliers
-Gráficos de barras para variables categóricas y su relación con el abandono
-Integración de visualizaciones con interpretación de resultados para generar insights de negocio

# Objetivos generales 

- Analizar el comportamiento de los clientes
- Identificar relaciones entre variables clave
- Evaluar factores asociados al abandono
- Proponer recomendaciones de negocio

# Datasets utilizados

El análisis se realizó utilizando el siguiente dataset:
-Nombre del archivo: novaretail_comportamiento_clientes_2024.csv
-Fuente: Dataset interno / simulado para análisis de comportamiento de clientes retail
-Descripción: Contiene información de clientes de retail, incluyendo variables relacionadas con edad, frecuencia de compras, comportamiento de consumo y actividad del cliente durante el año 2024.
-Uso en el proyecto: Se utilizó para realizar limpieza de datos, análisis exploratorio (EDA), segmentación de clientes, detección de patrones de consumo y outliers.

# Tecnologías utilizadas

-Python – Lenguaje principal para el análisis de datos
-Pandas – Manipulación, limpieza y transformación de datos
-NumPy – Operaciones numéricas y manejo de arrays
-Matplotlib – Visualización de datos mediante gráficos estáticos
-Seaborn – Visualización estadística para análisis exploratorio de datos (EDA)
-Jupyter Notebook / Google Colab – Entorno de desarrollo para análisis interactivo
-CSV (dataset) – Formato de almacenamiento de los datos utilizados

## Metodología

Se realizó un análisis exploratorio de datos (EDA) utilizando:
- Estadística descriptiva
- Matriz de correlación (Heatmap)
- Scatterplots para relaciones clave
- Correlación de Pearson y Spearman
- Correlación punto-biserial (numéricas vs abandono)
- V de Cramér (categóricas vs abandono)

## Principales hallazgos

- Se identificó un embudo de conversión:
Publicidad → Visitas → Compras → Ingreso
- Alta correlación entre compras_mes e ingreso_anual (~0.97), indicando posible redundancia.
- La inversión en publicidad tiene relación moderada con el tráfico (visitas).
- No se encontraron variables con fuerte capacidad para explicar el abandono.
- Satisfaccion y miembro_premium muestran una ligera relación con el churn.

## Limitaciones

- Correlación ≠ causalidad
- Alta colinealidad entre variables
- Falta de variables de experiencia del cliente

## Recomendaciones

-Mejorar la conversión de visitas a compras
-Analizar el impacto del programa premium en la retención
-Incorporar variables de experiencia del cliente
-Desarrollar modelos predictivos de churn

## Conclusión

El negocio presenta un flujo claro de conversión, pero el abandono no puede explicarse con las variables actuales, lo que sugiere la necesidad de profundizar en factores relacionados con la experiencia del cliente.

## Estructura del proyecto

retail-analysis/
│
├── README.md
├── requirements.txt
├── project_summary.md
│
├── data/
│   └── novaretail_comportamiento_clientes_2024.csv
│
└── notebooks/
    └── S8_Version-Estudiante-Project-Explorando factores de comportamiento en NovaRetail+.ipynb

## Autor

Alejandrina Osorio

Proyecto desarrollado como parte de formación en análisis de datos.
