# Informe de aprendizaje — Taller de Machine Learning No Supervisado

## Introducción

En este taller he trabajado con dos conjuntos de datos diferentes para aplicar técnicas de aprendizaje automático no supervisado: un dataset de setas, con variables categóricas, y otro de tarjetas de crédito, con variables numéricas. El objetivo ha sido explorar los datos, prepararlos y aplicar distintos algoritmos de clustering para identificar patrones y grupos.

## ¿Qué he aprendido?

Uno de los principales aprendizajes ha sido comprender que el preprocesamiento depende del tipo de datos con el que trabajamos.

En el dataset de setas aprendí a identificar valores ausentes que estaban representados mediante el carácter `?`, a tratar esos valores y a utilizar One-Hot Encoding para transformar las variables categóricas en un formato que los algoritmos pudieran procesar. También comprendí por qué es importante separar la etiqueta real antes de aplicar clustering: esta debe utilizarse únicamente para validar los resultados, no para construir los grupos.

En el dataset de tarjetas de crédito trabajé con variables numéricas, aprendiendo a tratar los valores ausentes mediante imputación con la mediana y a aplicar `StandardScaler` para evitar que las variables con escalas mayores dominaran los cálculos de distancia.

También aprendí a utilizar técnicas de reducción de dimensionalidad como PCA y t-SNE para explorar y visualizar conjuntos de datos con muchas variables. Comprendí que estas técnicas facilitan la interpretación, aunque sus objetivos y funcionamiento son diferentes.

Por otra parte, pude trabajar con distintos algoritmos de clustering, como K-Means, Agglomerative Clustering, Gaussian Mixture Models y DBSCAN. Aprendí que no existe un algoritmo que funcione mejor en todos los casos y que la elección depende de las características del conjunto de datos y de la métrica de distancia utilizada.

Finalmente, trabajé con diferentes métricas para evaluar los resultados. Comprendí la diferencia entre las métricas internas, que evalúan la estructura de los clusters, y las métricas como ARI y NMI, que permiten comparar los grupos obtenidos con etiquetas conocidas. También exploré Isolation Forest como técnica para detectar anomalías.

## Conclusión

Este taller me ha permitido comprender mejor el flujo de trabajo de un proyecto de aprendizaje no supervisado: explorar los datos, limpiarlos, transformarlos, seleccionar las técnicas adecuadas, evaluar los resultados e interpretar los patrones encontrados.

Sobre todo, he aprendido que obtener grupos mediante un algoritmo no es suficiente. Es necesario analizar si esos grupos tienen sentido, entender cómo se han formado y valorar si aportan información útil según el problema que queremos resolver.