# Reporte EDA — Airbnb Buenos Aires 2026

## Dataset
- Fuente: Inside Airbnb
- Fecha de scrape: enero 2026
- Filas analizadas: 27.348 propiedades
- Dataset limpio: P1 (72 columnas)

## Resumen de insights

### 1. Score por barrio
Barrios no turísticos como Coghlan y Villa Pueyrredón superan 
consistentemente en score a Palermo y Recoleta. La calidad 
no depende de la ubicación turística.

### 2. Camas vs frecuencia de arriendo
Correlación de Pearson = -0.008. El número de camas no determina 
la frecuencia de arriendo. El mercado está concentrado en 
propiedades de 1-5 camas.

### 3. Tipo de propiedad vs reseñas
Mann-Whitney p < 0.0001. Entire home/apt se arrienda 2.4 veces 
más frecuentemente que Private room (mediana 1.03 vs 0.42 reseñas/mes).

### 4. Evolución temporal
Caída abrupta en 2020 por pandemia. Crecimiento explosivo desde 2022, 
probablemente impulsado por devaluación del peso argentino.

### 5. Antigüedad vs score
Spearman = -0.151. La antigüedad no predice el score. 
Un anfitrión nuevo puede competir desde el primer día.

### 6. Forecast SARIMA
SARIMA(4,1,1)(1,0,0,12) proyecta continuidad del crecimiento 
con estacionalidad anual. Picos en noviembre-enero, valles en marzo-mayo.

## Recomendaciones accionables
1. Publicar en barrios no turísticos bien evaluados para menor competencia
2. No invertir en ampliar capacidad esperando más arriendos
3. Preferir publicar apartamento completo sobre habitación privada
4. Entrar al mercado en temporada baja (marzo-mayo) para acumular reputación
