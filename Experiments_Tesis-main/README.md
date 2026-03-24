# Repositorio de Tesis

Este repositorio contiene el código y experimentos para la investigación de modelos multimodales.

## 📁 Estructura

### Carpeta `Experiments`
Contiene los notebooks principales para el entrenamiento y evaluación de modelos.

#### Notebooks Principales:
- **`1-unimodality.ipynb`**: Experimentos con modelos para cada modalidad por separado. Incluye entrenamiento, evaluación y exportación de resultados.
- **`2-fusion-v2.ipynb`**: Experimentos con modelos multimodales utilizando diferentes estrategias de fusión (early, middle, late fusion). Exporta resultados finales.

#### Notebooks de Experimentación:
- **`fine-tuning-bert.ipynb`**: Fine-tuning del modelo BioClinicalBERT para datos clínicos
- **`mlm-bioclinicalbert.ipynb`**: Masked Language Modeling con BioClinicalBERT
- **`model-txt-ent-v2.ipynb`**: Pruebas de modelos para modalidad textual
- **`notes-to-embeddings.ipynb`**: Extracción de características textuales y generación de embeddings
- **`shap-bioclinicalbert.ipynb`**: Análisis de interpretabilidad con SHAP para BioClinicalBERT

### Carpeta `statistics_test`
Contiene análisis estadísticos, visualización de resultados e interpretabilidad de modelos.

#### Subcarpetas:
- **`data_per_model/`**: Predicciones del conjunto de validación para cada modalidad (AM, HEA, HF, TAB) y cada dataset (diseases, ecv, ent)
- **`Metamodel/`**: 
  - Implementación y pruebas del metamodelo
  - Cálculo de contribución de cada modalidad
  - Análisis SHAP por fuentes de datos
- **`Results_and_Data_Fusion/`**: Resultados de modelos multimodales organizados por estrategia:
  - `early/`: Fusión temprana (concatenación)
  - `middle/`: Fusión media (self-attention y secuencial)
  - `late/`: Fusión tardía (metamodelo)
- **`Results_and_Data_Unimodality/`**: Resultados de modelos unimodales con diferentes algoritmos (NN, RF, XGB) y estrategias (Binary Relevance, RAkEL)

#### Notebooks de Análisis:
- **`results_models.ipynb`**: Visualización de resultados de todos los modelos
- **`shap_tab.ipynb`**: Análisis de interpretabilidad con SHAP para la modalidad tabular
- **`statistics.ipynb`**: Pruebas de significancia estadística para comparación entre modelos