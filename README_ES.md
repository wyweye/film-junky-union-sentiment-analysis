# Film Junky Union — Clasificación de sentimientos en reseñas de películas

**Proyecto académico de Data Science en TripleTen.** Objetivo: clasificar reseñas positivas y negativas de IMDb, con requisito de **F1 ≥ 0.85**.

- **Datos:** 47,331 reseñas; 23,796 de entrenamiento y 23,535 de prueba.
- **Preparación:** normalización de texto, palabras vacías en inglés, TF-IDF y comparación de modelos.
- **Modelos:** referencia Dummy; regresión logística con TF-IDF; regresión logística con bigramas; lematización con spaCy + regresión logística; spaCy + LightGBM.
- **Mejor resultado reportado:** TF-IDF + regresión logística con **F1 = 0.8823**, AUC-ROC ≈ **0.95** y exactitud ≈ **0.88** en prueba.
- **Limitaciones:** reseñas con negaciones u opiniones mixtas y cambios en el lenguaje pueden ocasionar errores.

![Comparación de modelos](assets/model_f1_comparison.png)

El experimento opcional con BERT de 20 reseñas de entrenamiento y 20 de prueba no es comparable con los cuatro modelos evaluados con el conjunto completo. Se dejó desactivado por defecto en la versión pública.

## Qué contiene el repositorio

El notebook está en `notebooks/film_junky_union_sentiment_analysis.ipynb`. Las figuras se encuentran en `assets/`. Incluye `requirements.txt` y un archivo adicional de dependencias para BERT opcional.

Los datos originales no están incluidos. Para ejecutarlo, debe obtenerse una copia autorizada de `imdb_reviews.tsv` y guardarla en `data/` desde la raíz del repositorio. Es necesario instalar el modelo de spaCy `en_core_web_sm`. Los resultados citados provienen de la ejecución original y no se volvieron a calcular al preparar esta publicación.

Se retiraron comentarios internos del revisor y salidas individuales de texto. Se corrigió la ejecución opcional de BERT y se ajustó la lectura local de datos, sin reentrenar ni cambiar las métricas documentadas.
