# P2 · EDA y Storytelling con datos
## Airbnb Buenos Aires — enero 2026

![Python](https://img.shields.io/badge/Python-3.11-blue)
![pandas](https://img.shields.io/badge/pandas-2.0-green)
![seaborn](https://img.shields.io/badge/seaborn-visualización-orange)
![statsmodels](https://img.shields.io/badge/statsmodels-SARIMA-purple)

## Objetivo

Extraer insights accionables respondiendo 5 preguntas de negocio 
con evidencia estadística. No solo describir los datos sino formular 
hipótesis y validarlas con tests estadísticos.

## Preguntas de negocio respondidas

| # | Pregunta | Método | Resultado |
|---|---|---|---|
| 1 | ¿Varía el score según el barrio? | Ranking + filtro | Barrios no turísticos superan a Palermo |
| 2 | ¿Más camas = más arriendos? | Pearson | Correlación -0.008, sin relación |
| 3 | ¿Diferencia significativa por tipo de propiedad? | Mann-Whitney | p < 0.0001, sí hay diferencia |
| 4 | ¿Cómo evolucionó la oferta? | Serie temporal + STL | Caída pandemia 2020, explosión 2022+ |
| 5 | ¿Antigüedad predice el score? | Spearman | Correlación -0.151, sin relación práctica |

## Insights principales

1. Barrios no turísticos como Coghlan superan en score a Palermo y Recoleta
2. El número de camas no determina la frecuencia de arriendo
3. Entire home/apt se arrienda **2.4 veces más** que Private room (mediana 1.03 vs 0.42)
4. La oferta creció explosivamente desde 2022, probablemente por devaluación del peso
5. La antigüedad no garantiza calidad, un anfitrión nuevo puede competir desde el primer día

## Serie temporal y forecast SARIMA

Modelo **SARIMA(4,1,1)(1,0,0,12)** proyecta continuidad del crecimiento 
con estacionalidad anual. Picos en noviembre-enero, valles en marzo-mayo.

## Estructura

p2-airbnb-eda-storytelling/
├── data/
│   └── processed/           ← listings_clean.csv desde P1
├── notebooks/
│   └── 02_eda_storytelling.ipynb
└── reports/
└── eda_summary.md

## Cómo reproducir

```bash
pip install -r requirements.txt
jupyter notebook notebooks/02_eda_storytelling.ipynb
```

## Stack

Python · pandas · matplotlib · seaborn · scipy · statsmodels · pmdarima


