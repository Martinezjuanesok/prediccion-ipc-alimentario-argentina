# Informe Técnico Final: Modelado Predictivo y Simulación Presupuestaria (NEA)

## 1. Desempeño Comparativo en Conjunto de Prueba (Nov 2025 – Oct 2026)

| Modelo / Referencia | MAE (pp) | RMSE (pp) | R² |
| :--- | :---: | :---: | :---: |
| **HistGradientBoosting (Optimizado)** | **0,7124** | **0,9717** | **0,1987** |
| Baseline 1: Persistencia (`lag_1`) | 0,7603 | 1,0249 | 0,1084 |
| Baseline 2: Promedio Móvil 3 meses | 0,8594 | 1,1279 | -0,0797 |
| Ridge Regression (Optimizado) | 0,9567 | 1,1993 | -0,2208 |

- **Desempeño específico en Región Noreste (NEA):** `MAE = 0,6222 pp` en el período de evaluación fuera de muestra.
- **Hallazgo metodológico:** Mientras que `Ridge Regression` lideró la validación cruzada histórica por su capacidad de extrapolar el shock extremo de diciembre de 2023 (31,11%), sobrerreaccionó en el régimen de estabilización reciente. `HistGradientBoosting` con árboles poco profundos (`max_depth=2`) y alta regularización L2 logró generalizar mejor la dinámica actual.

## 2. Proyección Recursiva a 6 Meses con Simulación de Montecarlo (2.000 trayectorias)

| Mes | Var. Base (%) | Banda P10–P90 (%) | Acum. Optimista (P10) | Acum. Base (P50) | Acum. Cobertura (P90) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Noviembre 2026 | 2,75% | 1,55% – 3,87% | 1,55% | 2,73% | 3,87% |
| Diciembre 2026 | 2,94% | 1,71% – 4,15% | 4,03% | 5,72% | 7,48% |
| Enero 2027 | 3,34% | 2,14% – 4,49% | 7,07% | 9,25% | 11,50% |
| Febrero 2027 | 3,42% | 2,27% – 4,63% | 10,38% | 13,01% | 15,62% |
| Marzo 2027 | 3,63% | 2,50% – 4,79% | 14,10% | 17,12% | 20,09% |
| Abril 2027 | 3,42% | 2,17% – 4,63% | **17,72%** | **21,09%** | **24,61%** |

## 3. Recomendaciones Presupuestarias para Licitaciones Públicas (Corrientes)

Para evitar licitaciones desiertas por desfasaje inflacionario, se recomienda presupuestar sobre el techo de cobertura **P90** (que cubre el 90% de los escenarios simulados):

- **Licitación Pública N.º 13/26 (Base $150.000.000):**
  - Horizonte 3 meses (Ene 2027): Techo P90 de **$167.243.586,43** (reserva adicional de **$17.243.586,43**).
  - Horizonte 6 meses (Abr 2027): Techo P90 de **$186.908.365,80** (reserva adicional de **$36.908.365,80**).
- **Licitación Pública N.º 14/26 (Base $220.000.000):**
  - Horizonte 3 meses (Ene 2027): Techo P90 de **$245.290.593,43** (reserva adicional de **$25.290.593,43**).
  - Horizonte 6 meses (Abr 2027): Techo P90 de **$274.132.269,84** (reserva adicional de **$54.132.269,84**).
