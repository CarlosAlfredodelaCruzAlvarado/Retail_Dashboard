## ETL Log

Para este proyecto no se implementó un proceso ETL (Extract, Transform, Load) formal.

Los datos utilizados fueron generados y preparados previamente en archivos CSV, los cuales representan un conjunto de información estructurada y lista para análisis. Dado el alcance del proyecto —centrado en el modelado de datos, el desarrollo de métricas y la visualización en Power BI—, no fue necesario ejecutar un flujo ETL independiente.

Las transformaciones requeridas se realizaron directamente durante la importación de los datos en Power BI, utilizando Power Query para:
- Ajuste de tipos de datos.
- Limpieza básica de campos.
- Creación de columnas derivadas (por ejemplo, claves temporales).
- Construcción de la tabla puente mensual para el alineamiento de metas.

Este enfoque es adecuado para escenarios de análisis exploratorio, prototipos de negocio y dashboards ejecutivos basados en fuentes de datos ya estructuradas. En un entorno productivo con fuentes transaccionales en tiempo real, el proceso ETL se implementaría de forma independiente mediante herramientas especializadas.
