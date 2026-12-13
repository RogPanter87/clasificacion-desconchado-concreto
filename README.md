# Clasificación del desconchado térmico en concreto

Proyecto de Aprendizaje Automático de la Universidad Autónoma de Tamaulipas, 2026. Clasifica la presencia de desconchado térmico en probetas de concreto a partir de variables de composición, geometría y exposición al calor.

El conjunto publicado contiene 1 430 registros. Tras limpiar los datos quedaron **1 251 registros y 28 variables predictoras**. El notebook compara Naive Bayes, regresión logística, árbol de decisión, KNN, SVM y una red neuronal. Los modelos clásicos se ajustan con validación cruzada estratificada y se evalúan en un conjunto de prueba reservado.

## Resultado del SVM

| Métrica en prueba | Valor |
| --- | ---: |
| Exactitud | 88,0 % |
| Recall de la clase positiva | 83,3 % |
| F1 de la clase positiva | 0,75 |

El proyecto incluyó una interfaz de escritorio de inferencia. Esta publicación contiene el análisis y el entrenamiento.

## Ejecutar

1. Descarga `Spalling data.csv` de [Concrete Spalling Data, versión 1](https://doi.org/10.17632/dbkb2svrkm.1) y guárdalo en `data/Spalling data.csv`.
2. Instala las dependencias y abre [clasificacion_concreto.ipynb](clasificacion_concreto.ipynb) desde la raíz del repositorio.
3. Ejecuta las celdas en orden. El notebook guarda los modelos entrenados en `modelos_exportados/`.

```bash
python -m pip install notebook pandas numpy scikit-learn tensorflow matplotlib seaborn joblib
python -m notebook
```

**Datos.** Zhijian Yao, *Concrete Spalling Data*, Mendeley Data, 2026. [Dataset y licencia](https://data.mendeley.com/datasets/dbkb2svrkm/1)
