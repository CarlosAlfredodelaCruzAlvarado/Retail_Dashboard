## Data Assumptions

Este proyecto se desarrolló utilizando datos simulados, generados con base en un escenario realista de negocio. Para su correcta interpretación, se establecieron las siguientes suposiciones:

- Las ventas registradas en `fact_sales` representan transacciones individuales y no incluyen devoluciones posteriores. Las transacciones canceladas se consideran con monto cero y no afectan el total de ventas.

- Las metas de ventas (`fact_targets`) están definidas a nivel **mensual y por región**. No existen metas específicas por vendedor, producto o cliente.

- El porcentaje de avance contra la meta se calcula como un **ratio** entre ventas realizadas y meta mensual, donde un valor de 1 representa el 100 % de cumplimiento.

- Los descuentos se aplican directamente sobre el monto de la venta y ya están reflejados en el valor final (`Amount_MXN`).

- El calendario de análisis corresponde a un año completo y se asume que todas las fechas de ventas se encuentran dentro de dicho período.

- La tabla `dim_month` se utiliza exclusivamente como tabla puente para garantizar una correcta alineación temporal entre ventas y metas mensuales.

- El desempeño observado en el dashboard refleja únicamente el comportamiento de los datos proporcionados y no considera factores externos como campañas, estacionalidades extraordinarias o cambios estructurales del negocio.

- El dashboard está diseñado para análisis descriptivo y de seguimiento, no para predicción o forecasting.

Estas suposiciones permiten mantener un modelo claro, consistente y enfocado en el análisis del desempeño comercial.
