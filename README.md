# 📊 Predicción del IPC de Alimentos y Bebidas en Argentina (Foco NEA)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Martinezjuanesok/prediccion-ipc-alimentario-argentina/blob/main/notebooks/00_notebook_maestro_ipc_nea.ipynb)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML%20Pipeline-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-ETL%20%26%20EDA-150458?style=flat&logo=pandas&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Fuente](https://img.shields.io/badge/Datos-API%20Oficial%20INDEC-0072CE?style=flat)

**Sistema de Ciencia de Datos y Soporte a la Decisión (DSS)** desarrollado para proyectar a 6 meses la variación mensual del Índice de Precios al Consumidor (**División 01 — Alimentos y bebidas no alcohólicas**) en la región **Noreste (NEA)** y cuantificar reservas de cobertura presupuestaria mediante **Simulación de Montecarlo** aplicadas a licitaciones públicas en la provincia de Corrientes.

---

## 🎯 Problema de Negocio y Alcance

En la gestión de compras públicas alimentarias (como las **Licitaciones Públicas N.º 13/26 y 14/26** del Ministerio de Desarrollo Social de Corrientes), presupuestar partidas a 3 y 6 meses sin modelar la inercia inflacionaria ni la estacionalidad regional expone los pliegos a desfasajes de precios o licitaciones desiertas.

Este proyecto resuelve el problema integrando ingeniería de datos, series temporales supervisadas y simulación estocástica:

- **Cobertura histórica:** **235.683 registros** extraídos mediante consumo paginado de la API oficial del INDEC (`Dic 2016 – Oct 2026`), consolidados en **714 observaciones mensuales** en las 6 regiones estadísticas del país.
- **Evaluación temporal controlada (*holdout out-of-time*):** Partición cronológica estricta por mes calendario completo reservando los últimos 12 meses (`Nov 2025 – Oct 2026`) bajo un esquema *rolling one-step-ahead* —cada mes se predice a un paso utilizando los rezagos reales observados hasta el mes anterior, sin proyección recursiva fuera de muestra—, con escalado encapsulado dentro de `Pipeline` y ajuste de hiperparámetros mediante `TimeSeriesSplit` sobre el panel multirregional (ver alcance en *Supuestos y Limitaciones Metodológicas*).
- **Gestión de incertidumbre:** Proyección recursiva a 6 meses (`Nov 2026 – Abr 2027`) combinada con **2.000 trayectorias de Simulación de Montecarlo** calibradas con el error residual real fuera de muestra ($\sigma = 0,9154\text{ pp}$).

---

## 📈 Resultados del Modelado y Auditoría en el NEA

Tras evaluar cuatro arquitecturas (`Ridge Regression`, `Random Forest`, `Gradient Boosting` e `HistGradientBoosting`) contra dos líneas base de series temporales, **`HistGradientBoostingRegressor (Optimizado)`** con regularización $L_2$ obtuvo el mejor desempeño en el conjunto de prueba reservado:

| Modelo / Línea Base | MAE Nacional (pp) | RMSE Nacional (pp) | $R^2$ | MAE Específico NEA (pp) |
| :--- | :---: | :---: | :---: | :---: |
| **HistGradientBoosting (Optimizado)** | **0,7124** | **0,9717** | **0,1987** | **0,6222** |
| Baseline 1: Persistencia (`lag_1`) | 0,7603 | 1,0249 | 0,1084 | — |
| Baseline 2: Promedio Móvil 3m | 0,8594 | 1,1279 | -0,0797 | — |
| Ridge Regression (Optimizado) | 0,9567 | 1,1993 | -0,2208 | — |

<p align="center">
  <img src="visualizations/04_auditoria_test_e_importancia_hgb.png" alt="Auditoría en Test e Importancia de Variables" width="95%">
</p>

> **Hallazgo clave:** El análisis por *Permutation Importance* confirma que la señal macroeconómica nacional rezagada (`media_nacional_lag_1`) y la estacionalidad cíclica (`mes_cos`, `mes_sin`) son los principales impulsores predictivos en el NEA.

---

## 🔮 Proyección Semestral y Simulador Presupuestario (NEA)

La proyección recursiva para el semestre **Noviembre 2026 – Abril 2027** estima una inflación acumulada esperada de **21,09% (Escenario Base P50)**, dentro de un intervalo percentil simulado P10–P90 entre **17,72% (Optimista P10)** y **24,61% (Cobertura P90)**.

<p align="center">
  <img src="visualizations/05_pronostico_montecarlo_6m_nea.png" alt="Pronóstico a 6 Meses con Simulación de Montecarlo" width="95%">
</p>

### Aplicación a Licitaciones Públicas (Escenario de Cobertura P90)

Para dimensionar reservas presupuestarias en el **percentil 90 (P90)** frente a desvíos inflacionarios al alza durante la ejecución contractual (bajo el supuesto paramétrico de choques gaussianos independientes calibrados sobre los residuos del modelo):

> *Nota: Los montos base ($150 M y $220 M) modelan tramos operativos ilustrativos de ejecución parcial (sobre un presupuesto marco total de $24.090 millones consignado en el inventario de la Lic. 14/26).*

| Licitación de Referencia | Presupuesto Base | Horizonte | Escenario Base (P50) | Techo Cobertura (P90) | Reserva Adicional Sugerida |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Licitación Pública N.º 13/26** *(Módulos Alimentarios)* | $ 150.000.000 | 3 Meses *(Ene 2027)* | $ 163.874.326 | **$ 167.243.586** | **+$ 17.243.586** |
| **Licitación Pública N.º 13/26** *(Módulos Alimentarios)* | $ 150.000.000 | 6 Meses *(Abr 2027)* | $ 181.639.443 | **$ 186.908.366** | **+$ 36.908.366** |
| **Licitación Pública N.º 14/26** *(Insumos Comedores)* | $ 220.000.000 | 3 Meses *(Ene 2027)* | $ 240.349.012 | **$ 245.290.593** | **+$ 25.290.593** |
| **Licitación Pública N.º 14/26** *(Insumos Comedores)* | $ 220.000.000 | 6 Meses *(Abr 2027)* | $ 266.404.516 | **$ 274.132.270** | **+$ 54.132.270** |

---

## 🗂️ Arquitectura del Repositorio

    prediccion-ipc-alimentario-argentina/
    ├── docs/
    │   ├── bitacora/bitacora_desarrollo.md       # Registro cronológico por etapas (Jornadas 1–30)
    │   ├── informe_eda_etapa2.md                 # Hallazgos exploratorios, asimetría y ACF/PACF
    │   └── informe_final_modelado_dss.md         # Resultados de modelos, Montecarlo y licitaciones
    ├── notebooks/
    │   ├── 00_notebook_maestro_ipc_nea.ipynb     # Notebook consolidado ejecutable de punta a punta
    │   ├── 01_extraccion_y_eda_ipc.ipynb         # Etapas 1–2: API INDEC, limpieza y EDA regional
    │   └── 02_ingenieria_features_y_modelos.ipynb # Etapas 3–5: Features, ML, Montecarlo y DSS
    ├── results/
    │   ├── metrics/comparacion_modelos_test.csv  # Métricas finales en conjunto de prueba
    │   └── tables/                               # Tablas descriptivas, proyecciones y simulación
    └── visualizations/                           # Gráficos exportados en alta resolución (300 DPI)

---

## 🛠️ Stack Tecnológico y Reproducibilidad

* **Lenguaje y manipulación de datos:** `Python 3.11+`, `Pandas`, `NumPy`, `Requests`
* **Estadística y Machine Learning:** `Scikit-Learn` (`Pipeline`, `ColumnTransformer`, `TimeSeriesSplit`, `GridSearchCV`, `HistGradientBoostingRegressor`, `Ridge`, `RandomForestRegressor`), `Statsmodels` (`ACF/PACF`), `Joblib`
* **Visualización:** `Matplotlib`, `Seaborn`
## Cómo Ejecutar el Proyecto

- **Requisitos previos (Acceso privado y API Key):**
  - **Permisos en GitHub:** Al tratarse de un repositorio **privado**, debés contar con permisos de lectura/colaboración e iniciar sesión con tu cuenta autorizada en GitHub antes de abrir los enlaces *Open in Colab*.
  - **Credencial `INDEC_API_TOKEN`:** Debido a que la extracción histórica completa supera los 100 MB, los datos crudos no se versionan en `data/raw/`. Obtené tu API Key gratuita en el portal oficial de la API y cargala en el panel **Secretos** de Google Colab (ícono de llave a la izquierda) con el nombre `INDEC_API_TOKEN`, activando el acceso para el notebook *(si ya tenés los datos crudos guardados en tu carpeta de Google Drive, el notebook maestro permite omitir el token)*.
- **Vía Notebook Maestro (Recomendado — 1 clic en Google Colab):** Al abrir el notebook maestro en Colab, el entorno detecta automáticamente la carpeta del proyecto en Google Drive (`MyDrive/prediccion-ipc-alimentario-argentina`) o crea un directorio temporal en `/content/`, descarga la serie histórica mediante `INDEC_API_TOKEN` y ejecuta de punta a punta el ETL, EDA, modelado, simulación de Montecarlo y exportación de resultados. **Persistencia:** si se ejecuta sin montar Google Drive (usando `/content/`), los `.csv`, modelos `.joblib` y gráficos `.png` generados son efímeros y se pierden al cerrar la sesión; para conservarlos, montá Drive con la carpeta del proyecto o descargalos manualmente antes de desconectar.
- **Vía Notebooks Modulares (`01` → `02`):** Ambos notebooks esperan encontrar el proyecto en Google Drive. Primero descargá o cloná este repositorio y subí la carpeta raíz a la ruta exacta `MyDrive/prediccion-ipc-alimentario-argentina`. Luego, configurá `INDEC_API_TOKEN` en Secretos de Colab y corré completo el **Notebook 01 (ETL y EDA)** para descargar los datos y generar el archivo intermedio `data/interim/ipc_alimentos_eda_validado.csv` que consume el **Notebook 02 (Modelado y Montecarlo)**.

## Supuestos y Limitaciones Metodológicas

Para garantizar la transparencia técnica y orientar la evolución del sistema hacia un entorno productivo, se documentan los siguientes supuestos y limitaciones de diseño:

- **Validación cruzada en estructura de panel (Fecha × Regiones):** La evaluación final fuera de muestra (*holdout test*, donde `HistGradientBoosting` obtuvo un **MAE nacional de 0,7124 pp** y un **MAE específico de 0,6222 pp en el NEA**) se ejecutó mediante un corte cronológico estricto por mes calendario completo, garantizando ausencia de fuga temporal (*data leakage*) en las métricas de prueba. En cambio, para la búsqueda interna de hiperparámetros se empleó `TimeSeriesSplit` estándar sobre el panel apilado, lo que puede repartir observaciones de un mismo mes entre entrenamiento y validación en distintas regiones; como mejora planificada para la versión 2.0, se implementarán particiones temporales agrupadas por fecha única para evitar correlación contemporánea durante el ajuste de parámetros.
- **Calibración paramétrica de la incertidumbre (Montecarlo):** Las 2.000 trayectorias estocásticas asumen choques gaussianos independientes calibrados sobre el *pool* nacional de residuos con el objetivo de maximizar el tamaño muestral en la estimación de la varianza. En futuras iteraciones se incorporará *bootstrap* empírico no paramétrico calibrado exclusivamente sobre los residuos históricos de la región NEA, acompañado de *backtesting* formal de cobertura sobre los intervalos **P10–P90**.
- **Dinámica autorregresiva sin variables exógenas adelantadas:** El modelo captura la inercia inflacionaria, la estacionalidad y la volatilidad reciente de la serie oficial del INDEC, por lo que no anticipa *shocks* discretos exógenos (como saltos cambiarios abruptos o cambios regulatorios de tarifas) hasta que impactan en los registros mensuales.
- **Alcance presupuestario del simulador de licitaciones:** Los montos base modelados en el sistema de soporte a decisiones (**$150 M** para la Licitación 13/26 y **$220 M** para la Licitación 14/26) representan **tramos operativos ilustrativos de ejecución parcial** a 3 y 6 meses, y no el presupuesto marco completo de los expedientes (como los $24.090 millones consignados en el inventario de la Lic. 14/26).

---

**Autor:** Juan Esteban Martínez — Proyecto Final Integrador · *Diplomatura en Ciencia de Datos con R y Python*
