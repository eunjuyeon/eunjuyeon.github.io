---
layout: page
title: Busan Emergency Call Prediction
description: Predicting 119 emergency calls in Busan from weather, calendar, and neighborhood data
img: assets/img/projects/card-busan-feature-importance.jpg
importance: 7
category: development
permalink: /projects/busan-emergency-calls/
---

**Machine Learning (COSE362), Korea University · Fall 2025 · team project**

### Overview

Can daily weather, calendar, and neighborhood demographics predict how many 119 (fire and emergency) calls each neighborhood of Busan will receive?

### My role

- Preprocessed the data
- Built and evaluated the **KNN** and **decision tree** models, including tuning with grid search and analysis by temperature, typhoons, holidays, and beach season

### Data

- Daily 119 call counts per neighborhood in Busan, May 2020 – Oct 2023 (about 43k rows), with temperature, humidity, wind, gusts, and rainfall
- Call categories (traffic-accident EMS, rescue, mountain and water accidents, natural disasters, and more)
- Population statistics and administrative boundary shapefiles per neighborhood

### Approach

1. Feature engineering: holidays, temperature range, typhoon and beach-season indicators, coordinates from shapefiles, PCA on population features
2. Hierarchical clustering of neighborhoods by call patterns, used as a feature
3. Models compared: linear regression, KNN, decision tree, random forest, XGBoost
4. Validation with both a random split and a **time-based split**, to check how well the model forecasts future periods

### Results

| Model / setup | RMSE | MAE | R² |
| --- | --- | --- | --- |
| XGBoost, random split | 1.21 | 0.67 | 0.53 |
| XGBoost, time-based CV | 1.28 ± 0.09 | 0.72 ± 0.07 | 0.41 ± 0.07 |
| KNN (k = 10, distance weights), CV | 1.70 | – | – |
| Decision tree (max depth 10), CV | 1.80 | – | – |

Location and population were among the most important features, and wind speed ranked highest among weather variables.
Per-category models performed poorly because daily counts per category are very sparse, so predicting the total was far more reliable.

<div class="row mt-3 justify-content-center" style="margin-left:0;margin-right:0"><div class="col-12"><img src="/assets/img/projects/busan-feature-importance.jpg" class="img-fluid rounded" alt="Decision tree feature importance"></div></div>
<div class="caption">Top 20 feature importances from the decision tree model.</div>

### Tech

Python · pandas · scikit-learn · XGBoost · GeoPandas

### Links

- Code: [github.com/eunjuyeon/busan-119-call-prediction](https://github.com/eunjuyeon/busan-119-call-prediction)
- My sections of the report (Korean draft): [KNN and decision tree](/assets/pdf/busan-119-report-knn-decision-tree.pdf)
