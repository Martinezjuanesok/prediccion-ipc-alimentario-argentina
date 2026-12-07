

\# Predicción de Inflación Alimentaria en Argentina mediante Machine Learning



!\[Status](https://img.shields.io/badge/estado-en%20desarrollo-blue)

!\[Python](https://img.shields.io/badge/Python-3.x-blue)

!\[Scikit--learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-orange)

!\[Datos](https://img.shields.io/badge/Datos-INDEC-green)



\## Descripción



Proyecto académico de Ciencia de Datos y Machine Learning orientado al desarrollo de un sistema predictivo capaz de estimar la evolución mensual de los precios de alimentos en las seis regiones estadísticas de Argentina.



El proyecto utiliza información histórica del Índice de Precios al Consumidor (IPC), publicada por el Instituto Nacional de Estadística y Censos (INDEC).



La región Noreste (NEA) tendrá especial atención durante el análisis.



\## Problema organizacional



Los organismos gubernamentales que administran programas de asistencia alimentaria necesitan planificar los recursos económicos destinados a la adquisición de alimentos.



La variación de los precios genera incertidumbre sobre los recursos necesarios para sostener estas prestaciones durante períodos futuros.



Se propone desarrollar una herramienta de apoyo a la planificación presupuestaria mediante técnicas de aprendizaje automático.



Como antecedente organizacional se identifica una contratación pública del Ministerio de Desarrollo Social de Corrientes, correspondiente a la Licitación Pública N.º 14/26, cuyo objeto es la adquisición de un millón de módulos alimentarios.



El presupuesto oficial informado para dicha contratación asciende a $24.090.000.000.



Esta información se utiliza como evidencia documental del contexto organizacional, no como registro de gasto ejecutado ni como dato de entrenamiento del modelo.



\## Objetivo general



Desarrollar un sistema predictivo basado en técnicas de Machine Learning que permita estimar la evolución mensual de los precios de alimentos en las seis regiones estadísticas de Argentina, con especial atención a la región Noreste, para generar información que contribuya a la planificación presupuestaria de organismos públicos.



\## Alcance del proyecto



\- Fuente estadística principal: INDEC.

\- Categoría: Alimentos y bebidas no alcohólicas.

\- Cobertura: seis regiones estadísticas argentinas.

\- Región prioritaria: Noreste (NEA).

\- Frecuencia: mensual.

\- Variable objetivo: variación porcentual mensual del IPC alimentario.

\- Horizonte de predicción: seis meses.

\- Entorno de desarrollo: Google Colab.

\- Lenguaje: Python.



\## Metodología



El proyecto contempla las siguientes etapas:



1\. Obtención y comprensión de datos.

2\. Limpieza y preprocesamiento.

3\. Análisis exploratorio de datos (EDA).

4\. Ingeniería de características temporales.

5\. Construcción de pipelines con Scikit-learn.

6\. Entrenamiento y comparación de modelos.

7\. Optimización de hiperparámetros.

8\. Evaluación mediante validación temporal.

9\. Selección del mejor modelo.

10\. Estimación de incertidumbre.

11\. Pronósticos de seis meses.

12\. Simulación de planificación presupuestaria.

13\. Visualización y documentación de resultados.



\## Modelos propuestos



\- Ridge Regression.

\- Random Forest Regressor.

\- Gradient Boosting Regressor.

\- HistGradientBoosting Regressor.



También se utilizarán modelos de referencia basados en valores históricos para evaluar la mejora predictiva.



\## Tecnologías



\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Scikit-learn

\- SciPy

\- Joblib

\- Google Colab

\- Git y GitHub



\## Estructura del repositorio



```text

docs/             Documentación del proyecto

data/             Datos originales y procesados

notebooks/        Notebooks de Google Colab

src/              Código Python reutilizable

models/           Modelos entrenados

results/          Métricas y pronósticos

visualizations/   Gráficos

references/       Fuentes oficiales y licitaciones

presentation/     Presentación y defensa

```



\## Valorización organizacional



Se desarrollará un simulador presupuestario que permitirá estimar la evolución del costo de una canasta alimentaria de composición constante a partir de los pronósticos obtenidos.



Se comparará la precisión presupuestaria del modelo seleccionado con métodos tradicionales mediante simulaciones retrospectivas.



Los escenarios monetarios que no provengan de información institucional verificable serán identificados como hipotéticos.



\## Limitaciones



El IPC representa la evolución de los precios al consumidor y no necesariamente los precios efectivos de adquisición de los organismos públicos.



El sistema será un prototipo académico de apoyo a la planificación, no una herramienta implementada oficialmente en una institución.



\## Fuentes de información



\- \[INDEC - Índice de Precios al Consumidor](https://www.indec.gob.ar/indec/web/Nivel4-Tema-3-5-31-0)

\- \[Portal de Transparencia de Corrientes](https://transparencia.corrientes.gob.ar/)

\- \[Datos Abiertos de Corrientes](https://datos.ciudaddecorrientes.gov.ar/)



\## Estado del proyecto



Actualmente en etapa de definición, documentación y preparación de datos.



Los resultados, métricas y pronósticos se incorporarán a medida que avance el desarrollo.



\---



Proyecto desarrollado con fines académicos y de portfolio profesional.

