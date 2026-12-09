![Portada](Portada%20de%20proyecto%20de%20aprendizaje%20no%20supervisado.png)
 # Proyecto IX - Aprendizaje no supervisado

## Autor
Eddy Santana Batista

## Formacion
Bootcamp Data Analyst - Factoria F5

## Objetivo
Aplicar tecnicas de aprendizaje no supervisado
para identificar patrones, segmentos y anomalias.

## Notebook 1 - Setas
- Analisis exploratorio de datos.
- Codificacion de variables categoricas.
- PCA y t-SNE.
- K-Means, clustering jerarquico, GMM y DBSCAN.
- Evaluacion mediante ARI y NMI.
- Isolation Forest.
- 8124 observaciones analizadas.
- 407 observaciones atipicas.

## Notebook 2 - Tarjetas de credito
- 8950 clientes y 17 variables numericas.
- Imputacion de nulos y estandarizacion.
- PCA: 7 componentes para superar el 80% de varianza.
- Comparacion de algoritmos de clustering.
- K-Means: 3 segmentos.
- Silueta final: 0.2846.
- DBSCAN: 239 observaciones consideradas ruido.
- Isolation Forest: 448 clientes atipicos.
- Interpretacion comercial de los segmentos.

## Notebooks
- [Setas](notebooks/workshop-clustering-Mushrooms.ipynb)
- [Tarjetas de credito](notebooks/workshop-clustering-creditcard.ipynb)

## Instalacion
    python -m venv .venv
    .\.venv\Scripts\python.exe -m pip install -r requirements.txt
    .\.venv\Scripts\python.exe -m jupyter lab

## Verificacion
- Notebook de setas: 57 celdas.
- Notebook de tarjetas: 41 celdas.
- Ambos notebooks: cero errores guardados.

## Fuente original
https://github.com/Factoria-F5-madrid/DA-Project-Unsupervised-ML

## Descarga de los datos

Los datasets originales estan disponibles en:
https://drive.google.com/drive/folders/1apSXjn6eQ5o9RdutbD4skSjvH6ytvR06?usp=sharing

Descargar y guardar los archivos en:
- data/mushrooms.csv
- data/credit_card.csv

## Reproducibilidad

Ejecutar los notebooks desde JupyterLab utilizando
el entorno virtual del proyecto.
