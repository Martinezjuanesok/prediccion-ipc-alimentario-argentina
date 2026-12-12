# Informe Técnico Final: Modelado Predictivo y Simulación Presupuestaria (NEA)

## 1. Desempeño comparativo en conjunto de prueba (noviembre de 2025 – octubre de 2026)

La evaluación fuera de muestra (*holdout out-of-time*) se realizó mediante un corte cronológico estricto por mes calendario completo, bajo un esquema *rolling one-step-ahead*: cada mes se predice a un paso utilizando los rezagos reales observados hasta el mes anterior. No se realiza una proyección recursiva durante el período de prueba.

| Modelo / Referencia | MAE (pp) | RMSE (pp) | R² |
| :--- | :---: | :---: | :---: |
| **HistGradientBoosting (Optimizado)** | **0,7124** | **0,9717** | **0,1987** |
| Baseline 1: Persistencia (`lag_1`) | 0,7603 | 1,0249 | 0,1084 |
| Baseline 2: Promedio móvil de 3 meses | 0,8594 | 1,1279 | -0,0797 |
| Ridge Regression (Optimizado) | 0,9567 | 1,1993 | -0,2208 |

- **Desempeño específico en la región Noreste (NEA):** MAE de `0,6222 pp` durante el período de evaluación fuera de muestra.
- **Hallazgo metodológico:** Ridge Regression lideró la validación cruzada histórica, en parte por su respuesta al shock extremo de diciembre de 2023 (31,11%), pero sobrerreaccionó en el régimen de estabilización reciente. HistGradientBoosting, con árboles poco profundos (`max_depth=2`) y regularización L2, obtuvo mejores resultados en el conjunto de prueba.

## 2. Proyección recursiva a 6 meses con simulación de Montecarlo (2.000 trayectorias)

A partir del modelo entrenado con la serie histórica completa, se generó una proyección recursiva semestral. Las trayectorias de Montecarlo se simularon con choques gaussianos independientes, calibrados con el desvío residual agrupado de las regiones (`σ = 0,9154 pp`). Los valores P10–P90 son cuantiles de las trayectorias simuladas, no una cobertura estadística validada.

| Mes | Variación base (%) | Intervalo simulado P10–P90 (%) | Acumulada P10 (%) | Acumulada P50 (%) | Acumulada P90 (%) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Noviembre de 2026 | 2,75% | 1,55%–3,87% | 1,55% | 2,73% | 3,87% |
| Diciembre de 2026 | 2,94% | 1,71%–4,15% | 4,03% | 5,72% | 7,48% |
| Enero de 2027 | 3,34% | 2,14%–4,49% | 7,07% | 9,25% | 11,50% |
| Febrero de 2027 | 3,42% | 2,27%–4,63% | 10,38% | 13,01% | 15,62% |
| Marzo de 2027 | 3,63% | 2,50%–4,79% | 14,10% | 17,12% | 20,09% |
| Abril de 2027 | 3,42% | 2,17%–4,63% | **17,72%** | **21,09%** | **24,61%** |

## 3. Escenarios presupuestarios ilustrativos para licitaciones públicas (Corrientes)

Como ejercicio de sensibilidad presupuestaria, se estiman importes asociados al cuantil P90 de las trayectorias simuladas de inflación.

> **Alcance y supuestos**
>
> - Los montos base de **$150.000.000** para la Licitación 13/26 y **$220.000.000** para la Licitación 14/26 representan tramos operativos ilustrativos de ejecución parcial a 3 y 6 meses; no corresponden a los presupuestos marco completos. El inventario consigna un presupuesto oficial de **$24.090 millones** para la Licitación 14/26.
> - El P90 es el cuantil 90 de las 2.000 trayectorias simuladas bajo el supuesto de choques gaussianos independientes calibrados con el desvío residual agrupado de las regiones (`σ = 0,9154 pp`). Es una referencia cuantitativa bajo esos supuestos, no una cobertura estadística garantizada. El *backtesting* formal de cobertura y el *bootstrap* específico sobre residuos del NEA quedan planificados para la versión 2.0.

- **Licitación Pública N.º 13/26 — Módulos Alimentarios** (tramo base ilustrativo: $150.000.000)
  - Horizonte de 3 meses (enero de 2027): P90 de **$167.243.586,43**; reserva adicional de **$17.243.586,43**.
  - Horizonte de 6 meses (abril de 2027): P90 de **$186.908.365,80**; reserva adicional de **$36.908.365,80**.

- **Licitación Pública N.º 14/26 — Insumos para comedores** (tramo base ilustrativo: $220.000.000)
  - Horizonte de 3 meses (enero de 2027): P90 de **$245.290.593,43**; reserva adicional de **$25.290.593,43**.
  - Horizonte de 6 meses (abril de 2027): P90 de **$274.132.269,84**; reserva adicional de **$54.132.269,84**.
