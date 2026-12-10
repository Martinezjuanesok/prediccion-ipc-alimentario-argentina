# Predicción del IPC de Alimentos y Bebidas no Alcohólicas en Argentina (Foco NEA)

Sistema de Ciencia de Datos y Soporte a la Decisión (DSS) desarrollado para proyectar a 6 meses la variación mensual del Índice de Precios al Consumidor (División 01 — INDEC) en la región **Noreste (NEA)** y cuantificar reservas de cobertura presupuestaria mediante **Simulación de Montecarlo** aplicadas a licitaciones públicas en la provincia de Corrientes.

## Arquitectura del Repositorio

- `docs/bitacora/bitacora_desarrollo.md`: Registro cronológico por etapas.
- `docs/informe_eda_etapa2.md`: Hallazgos exploratorios y análisis ACF/PACF.
- `docs/informe_final_modelado_dss.md`: Resultados de modelos, Montecarlo y licitaciones.
- `notebooks/00_notebook_maestro_ipc_nea.ipynb`: Notebook consolidado ejecutable de punta a punta.
- `notebooks/01_extraccion_y_eda_ipc.ipynb`: Etapas 1 y 2 (API INDEC, limpieza y EDA regional).
- `notebooks/02_ingenieria_features_y_modelos.ipynb`: Etapas 3 a 5 (Features, ML, Montecarlo y DSS).
- `results/metrics/comparacion_modelos_test.csv`: Métricas finales en conjunto de prueba.
- `results/tables/`: Tablas descriptivas, proyecciones y simulación presupuestaria.
- `visualizations/`: Gráficos exportados en alta resolución (300 DPI).

## Resultados Clave

- **Cobertura de datos:** 235.683 registros extraídos de la API oficial del INDEC (Dic 2016 – Oct 2026) consolidados en 714 observaciones mensuales de la División 01 en 6 regiones.
- **Modelo ganador:** `HistGradientBoostingRegressor (Optimizado)` con regularización L2, logrando un **MAE de 0,7124 pp** a nivel nacional y **0,6222 pp** específicamente en la región **Noreste (NEA)** sobre los 12 meses de evaluación fuera de muestra.
- **Proyección semestral NEA (Nov 2026 – Abr 2027):** Inflación acumulada esperada de **21,09%** (Escenario Base P50), dentro de una banda del 80% de confianza entre **17,72% (P10)** y **24,61% (P90)**.
