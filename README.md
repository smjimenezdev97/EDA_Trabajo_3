# World Happiness Report 2024 — Análisis Exploratorio y Machine Learning

Análisis completo del **World Happiness Report 2024**, un estudio que mide el nivel de felicidad de los países del mundo mediante encuestas basadas en la Escalera de Cantril (escala del 0 al 10). El objetivo es identificar qué factores socioeconómicos influyen más en la felicidad de los países y agruparlos según patrones similares.

**Dataset:** [World Happiness Report 2024 — Kaggle](https://www.kaggle.com/datasets/jainaru/world-happiness-report-2024-yearly-updated)

---

## Variables del Dataset

| Variable | Descripción |
|----------|-------------|
| `Country name` | Nombre del país |
| `Regional indicator` | Región geográfica |
| `Ladder score` | Puntuación de felicidad (0–10) |
| `Log GDP per capita` | PIB per cápita (logaritmo) |
| `Social support` | Nivel de soporte social |
| `Healthy life expectancy` | Esperanza de vida saludable |
| `Freedom to make life choices` | Libertad para tomar decisiones |
| `Generosity` | Nivel de generosidad |
| `Perceptions of corruption` | Percepción de corrupción |
| `Dystopia + residual` | Benchmark contra país hipotético menos feliz |

---

## Limpieza y Transformación

Se encontraron **3 países** con datos faltantes en todas las variables numéricas: Bahrain, Tajikistan y State of Palestine. Se rellenaron con la **mediana de su región** para no perder registros.

Se renombraron todas las columnas a formato `snake_case` para facilitar el manejo en código (ej: `Country name` → `country`, `Ladder score` → `happiness_score`).

Se crearon dos variables nuevas: `ci_range` (rango del intervalo de confianza del score) y `happiness_level` (categorización en 4 niveles: Bajo, Medio, Alto, Muy Alto).

---

## Análisis Exploratorio (EDA)

A continuación se presenta el happiness score promedio por cada región:

| Región | Media | Mediana | Desv. Estándar | Países |
|--------|-------|---------|----------------|--------|
| North America and ANZ | 6.928 | 6.964 | 0.151 | 4 |
| Western Europe | 6.842 | 6.866 | 0.538 | 20 |
| Central and Eastern Europe | 6.171 | 6.257 | 0.495 | 17 |
| Latin America and Caribbean | 6.143 | 6.188 | 0.377 | 19 |
| East Asia | 5.934 | 6.015 | 0.399 | 6 |
| Southeast Asia | 5.552 | 5.975 | 0.780 | 9 |
| Commonwealth of Independent States | 5.538 | 5.584 | 0.481 | 10 |
| Middle East and North Africa | 5.200 | 4.975 | 1.260 | 17 |
| Sub-Saharan Africa | 4.330 | 4.377 | 0.704 | 35 |
| South Asia | 3.896 | 3.976 | 1.177 | 6 |

Los **países más felices** son Finland, Denmark, Iceland, Sweden, Israel, Netherlands, Norway, Luxembourg, Switzerland y Australia (scores entre ~7.1 y ~7.8). Los **menos felices** son Afghanistan (~1.7), Lebanon (~2.7), Lesotho (~3.0), Sierra Leone, Congo (Kinshasa), Zimbabwe, Botswana, Malawi, Zambia y Eswatini (scores entre ~3.0 y ~3.5).

**Hallazgos principales:**

- North America and ANZ lidera con una media de 6.928, mientras que South Asia tiene apenas 3.896 — una diferencia de más de 3 puntos.
- Middle East and North Africa es la región más desigual (desviación estándar de 1.260), donde coexisten países como Israel con Lebanon.
- Las correlaciones más fuertes con la felicidad son PIB per cápita, soporte social y esperanza de vida. La generosidad tiene una correlación débil.
- África Subsahariana concentra la mayor cantidad de países (35) y el score promedio más bajo después de South Asia.

---

## Visualizaciones

Se generaron gráficos con matplotlib, seaborn, plotly y folium, incluyendo: histograma y boxplot del happiness score, boxplot por región, matriz de correlaciones, scatter plots con regresión de cada variable vs happiness, barras de top 10 y bottom 10 países, mapa mundial interactivo (choropleth), scatter interactivo de PIB vs felicidad por región, radar chart comparativo entre los 5 más y menos felices, y mapa con Folium de los extremos.

---

## Machine Learning

Se entrenaron 3 modelos de regresión para predecir el happiness score:

| Modelo | R² | MAE |
|--------|----|-----|
| **Linear Regression** | **0.8287** | **0.3381** |
| Random Forest | 0.8073 | 0.3282 |
| Gradient Boosting | 0.8006 | 0.3651 |

Linear Regression resultó ser el mejor modelo con un R² de 0.8287, lo que significa que explica el 82.87% de la varianza. El MAE de 0.34 indica que las predicciones se desvían en promedio solo 0.34 puntos sobre 10. Esto sugiere que la relación entre las variables y la felicidad es predominantemente lineal.

También se aplicó **K-Means clustering** (K=4) para agrupar países con características similares:

| Cluster | PIB | Soporte Social | Esperanza Vida | Libertad | Generosidad | Corrupción | Happiness | Países |
|---------|-----|----------------|----------------|----------|-------------|------------|-----------|--------|
| 0 | 1.536 | 1.273 | 0.590 | 0.630 | 0.094 | 0.119 | 5.889 | 61 |
| 1 | 1.908 | 1.420 | 0.703 | 0.755 | 0.197 | 0.391 | 6.939 | 22 |
| 2 | 0.869 | 0.727 | 0.318 | 0.501 | 0.145 | 0.110 | 4.172 | 40 |
| 3 | 1.340 | 1.219 | 0.522 | 0.672 | 0.246 | 0.090 | 5.582 | 20 |

El **Cluster 1** (22 países) agrupa a los de mayor desarrollo y felicidad (Europa Occidental, Norteamérica) con un happiness de 6.939. El **Cluster 0** es el más grande (61 países) con desarrollo medio-alto y happiness de 5.889, incluyendo Latinoamérica, Europa del Este y Asia. El **Cluster 3** (20 países) destaca por tener la mayor generosidad pero baja percepción de corrupción. El **Cluster 2** (40 países) tiene los indicadores más bajos en todas las variables, con happiness de 4.172, y agrupa mayormente a África Subsahariana y Sur de Asia.

---

## Conclusiones

1. El PIB per cápita es el predictor más fuerte de felicidad, pero la relación es logarítmica — los incrementos importan más en países de bajos ingresos.
2. El soporte social es casi tan importante como la riqueza económica para la felicidad de un país.
3. Países con mayor libertad de elección reportan scores más altos, incluso controlando por ingresos.
4. La generosidad tiene poca correlación con el happiness score a nivel nacional.
5. Afghanistan es un caso extremo (score ~1.7), más de 2 desviaciones estándar por debajo del promedio global.
6. Linear Regression superó a modelos más complejos (R²=0.8287), confirmando que la relación entre variables y felicidad es lineal.
7. El clustering revela 4 perfiles claros de países, donde el grupo más desarrollado (22 países) tiene un happiness 66% mayor que el menos desarrollado (40 países).

---

## Tecnologías

Python 3.12, Pandas, NumPy, Matplotlib, Seaborn, Plotly, Folium, Scikit-Learn.

---

## Integrantes

| Nombre | Rol |
|--------|-----|
| Santiago Jiménez | Coordinador |
| Carla Vallejo | Colaboradora |
| María José Angos | Colaboradora |

---

## Estructura del Repositorio

```
├── README.md                          # Documentación del proyecto
├── World-happiness-report-2024.csv    # Dataset original
├── notebook.ipynb                     # Notebook con todo el análisis
```
