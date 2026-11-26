# 📊 Análisis de Datos y Machine Learning en R

Repositorio con trabajos prácticos de manipulación de datos (*Data Wrangling*) y modelos predictivos desarrollados en **R** durante la **Tecnicatura Superior en Ciencia de Datos e Inteligencia Artificial (IFTS 18)**.

## 📂 Contenido del repositorio

* **`tp4_data_wrangling_tidyverse.R`**: Limpieza, filtrado, transformación y resumen estadístico de datos utilizando `tidyverse` (`dplyr`, `tidyr` y `tibble`) sobre los datasets `mtcars`, `pokemon.csv` y `Dinos.csv` (incluye separación de columnas taxonómicas con `separate()`).
* **`tp5_arboles_clasificacion.R`**: Entrenamiento y evaluación de modelos de **Árboles de Decisión** (`rpart`) con partición *train/test* (75/25), ajuste de hiperparámetros (*pruning* con `rpart.control`) para evitar *overfitting* y validación mediante matrices de confusión (`caret`).

## 🛠️ Librerías y técnicas aplicadas

* **Lenguaje:** R
* **Manipulación y limpieza:** `tidyverse` (`dplyr`, `tidyr`, `tibble`)
* **Modelado y evaluación:** `rpart`, `rpart.plot`, `caret`, `caTools`
* **Técnicas:** Selección y filtrado de variables, creación de columnas condicionales (`mutate`, `ifelse`), separación de cadenas (`separate`), división de muestras y evaluación de *Accuracy*.
