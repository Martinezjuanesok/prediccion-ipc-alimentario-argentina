# Bitácora de Desarrollo del Proyecto

Registro cronológico de hitos técnicos y decisiones metodológicas.

## Etapa 1: Definición del proyecto y obtención de datos (Jornadas 1–8)
- **Definición y contexto:** Se delimitó el problema de planificación presupuestaria alimentaria tomando como referencia territorial la provincia de Corrientes (Licitaciones Públicas N.º 13/26 y 14/26 del Ministerio de Desarrollo Social).
- **Extracción API INDEC:** Conexión autenticada al endpoint `/v1/ipc_nacional`. Descarga paginada completa de 235.683 registros (diciembre 2016 – octubre 2026) resguardada en capa cruda (`data/raw/`).
- **Control de calidad:** Verificación de integridad sobre las 6 regiones estadísticas (`GBA`, `Pampeana`, `Noreste`, `Noroeste`, `Cuyo`, `Patagonia`) en la División 01 (*Alimentos y bebidas no alcohólicas*).

## Etapa 2: Preparación y análisis exploratorio de datos (Jornadas 9–13)
- **Normalización y validación:** Reestructuración tabular de formato largo a ancho (714 registros mensuales). Se validó que la variación mensual calculada sobre el índice oficial (`var_mensual_calc`) difiere en menos de 0,05 pp respecto de la variación publicada redondeada (`v_m`).
- **Análisis descriptivo y visual:** Generación de métricas por región y gráficos de tendencia, estacionalidad y autocorrelación (ACF/PACF) con foco en el Noreste (NEA).
