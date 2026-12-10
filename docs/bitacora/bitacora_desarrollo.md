# Bitácora de Desarrollo del Proyecto

Registro cronológico de hitos técnicos y decisiones metodológicas.

## Etapa 1: Definición del proyecto y obtención de datos (Jornadas 1–8)
- **Definición y contexto:** Se delimitó el problema de planificación presupuestaria alimentaria tomando como referencia territorial la provincia de Corrientes (Licitaciones Públicas N.º 13/26 y 14/26 del Ministerio de Desarrollo Social).
- **Extracción API INDEC:** Conexión autenticada al endpoint `/v1/ipc_nacional`. Descarga paginada completa de 235.683 registros (diciembre 2016 – octubre 2026) resguardada en capa cruda (`data/raw/`).
- **Control de calidad:** Verificación de integridad sobre las 6 regiones estadísticas (`GBA`, `Pampeana`, `Noreste`, `Noroeste`, `Cuyo`, `Patagonia`) en la División 01 (*Alimentos y bebidas no alcohólicas*).

## Etapa 2: Preparación y análisis exploratorio de datos (Jornadas 9–13)
- **Normalización y validación:** Reestructuración tabular de formato largo a ancho (714 registros mensuales). Se validó que la variación mensual calculada sobre el índice oficial (`var_mensual_calc`) difiere en menos de 0,05 pp respecto de la variación publicada redondeada (`v_m`).
- **Análisis descriptivo y visual:** Generación de métricas por región y gráficos de tendencia, estacionalidad y autocorrelación (ACF/PACF) con foco en el Noreste (NEA).

## Etapa 3: Ingeniería de características y arquitectura ML (Jornadas 14–18)
- **Feature Engineering sin fuga de datos:** Creación de rezagos (`lag_1`, `lag_2`, `lag_3`, `lag_6`), medias y desvíos móviles desplazados (`rolling_mean_3`, `rolling_std_3`, `rolling_mean_6`), aceleración mensual (`aceleracion_1m`), promedio nacional rezagado (`media_nacional_lag_1`) y codificación trigonométrica del mes (`mes_sin`, `mes_cos`). Dataset efectivo de 672 observaciones (112 meses por región).
- **Partición temporal y baselines:** División cronológica estricta reservando los últimos 12 meses (`Nov 2025 – Oct 2026`) como conjunto de prueba (*Test*). Establecimiento de líneas base: Persistencia (`MAE = 0,7603 pp` en Test) y Promedio Móvil 3m (`MAE = 0,8594 pp`).

## Etapa 4: Competencia de algoritmos y optimización (Jornadas 19–24)
- **Evaluación comparativa:** Se evaluaron cuatro arquitecturas (`Ridge Regression`, `Random Forest`, `Gradient Boosting` e `HistGradientBoosting`) mediante `TimeSeriesSplit` (5 cortes) y `GridSearchCV`.
- **Selección del modelo ganador:** `HistGradientBoosting (Optimizado)` con regularización fuerte (`max_depth=2`, `min_samples_leaf=30`, `l2_regularization=50.0`, `learning_rate=0.1`) obtuvo el mejor desempeño en Test (`MAE = 0,7124 pp`, `RMSE = 0,9717 pp`, `R² = 0,1987`), superando tanto a los baselines como a la regresión lineal en el régimen inflacionario vigente.

## Etapa 5: Auditoría regional, Simulación de Montecarlo y DSS (Jornadas 25–30)
- **Auditoría en el NEA:** El error absoluto medio específico en el Noreste descendió a `0,6222 pp` (con desvío residual global `sigma = 0,9154 pp`). La importancia por permutación confirmó el peso dominante de `media_nacional_lag_1` y la estacionalidad (`mes_cos`, `mes_sin`).
- **Proyección a 6 meses y Simulador Presupuestario:** Reentrenamiento con el 100% de la serie histórica hasta octubre de 2026, proyección recursiva (`Nov 2026 – Abr 2027`) con 2.000 trayectorias de Montecarlo y cálculo de reservas de cobertura (`P90`) aplicadas a las Licitaciones Públicas N.º 13/26 y 14/26.
