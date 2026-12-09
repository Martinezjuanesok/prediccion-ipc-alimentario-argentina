# Informe Exploratorio de Datos (EDA) — Etapa 2

## 1. Cobertura y Calidad de Datos
- **Período analizado:** Enero 2017 – Octubre 2026 (118 variaciones mensuales por región; diciembre 2016 actúa como mes base `100.0000`).
- **Cobertura geográfica:** 6 regiones estadísticas del INDEC (708 observaciones efectivas para modelado).
- **Integridad:** Sin valores faltantes ni duplicados tras el pivoteo de la División 01 (*Alimentos y bebidas no alcohólicas*).

## 2. Hallazgos Principales
1. **Comportamiento del Noreste (NEA):** Presenta una mediana mensual de **3,23%** (frente a **3,31%** del resto del país) y una media de **4,31%**, pero registra el pico mensual más alto de toda Argentina (**31,11%** en diciembre de 2023) y la mayor asimetría positiva (**3,58**).
2. **Sesgo y elección de métricas:** La diferencia de más de 1 punto porcentual entre media y mediana en todas las regiones evidencia una distribución asimétrica hacia la derecha. Por ello, la evaluación de modelos combinará **MAE** (robusto a valores extremos) y **RMSE**.
3. **Estacionalidad intra-anual:** En el NEA, los meses del primer trimestre (especialmente marzo) y diciembre muestran las medianas más elevadas, mientras que el trimestre mayo–julio concentra las variaciones más moderadas.
4. **Memoria temporal (ACF / PACF):** La función de autocorrelación parcial (PACF) muestra significancia estadística directa en los rezagos **1 mes (`lag_1` ≈ 0,70)** y **3 meses (`lag_3` ≈ 0,37)**, fundamentando la ventana de rezagos para la Etapa 3.
