# BACKLOG — Definición y alcance

## Objetivo de negocio

### Objetivo ejecutivo del dashboard
Proporcionar a la gerencia comercial una vista clara y actualizada del desempeño de ventas, permitiendo evaluar el avance real frente a las metas establecidas, detectar desviaciones oportunamente y apoyar la toma de decisiones estratégicas.

### Audiencia objetivo
- Gerencia comercial
- Dirección / liderazgo de ventas

### KPIs principales

#### Ventas realizadas
Monto total de ventas concretadas en el período seleccionado, utilizado como indicador principal del desempeño comercial.

#### Meta de ventas
Objetivo de ventas definido para el período (mensual o trimestral), que sirve como referencia para evaluar el cumplimiento de los objetivos comerciales.

#### % avance vs meta
Porcentaje que representa el nivel de cumplimiento de la meta de ventas, permitiendo identificar de forma inmediata si el desempeño está por encima o por debajo de lo esperado.

#### Salidas totales del mes
Volumen total de unidades vendidas durante el mes, útil para analizar la actividad operativa y la rotación de productos.

#### Salidas acumuladas (MTD)
Unidades vendidas acumuladas desde el inicio del mes hasta la fecha actual, facilitando el seguimiento del ritmo de ventas dentro del período.

#### Clientes únicos con compra
Número de clientes distintos que realizaron al menos una compra en el período, indicador clave de alcance comercial y penetración de mercado.

#### Variación vs meta (en monto)
Diferencia absoluta entre ventas realizadas y meta.

### Dimensiones de análisis

#### Tiempo
Análisis del desempeño por día, semana, mes y trimestre para identificar tendencias, estacionalidad y variaciones en el comportamiento de ventas.

#### Región
Comparación del rendimiento de ventas por zona geográfica, permitiendo detectar regiones con mejor desempeño o áreas de oportunidad.

#### Vendedor
Evaluación del desempeño individual de cada vendedor, apoyando el seguimiento de productividad y la gestión del equipo comercial.

#### Producto / categoría
Análisis de ventas por tipo de producto y categoría para identificar los productos más relevantes y optimizar el portafolio comercial.

#### Cliente / segmento
Segmentación de clientes según su perfil para entender patrones de compra y orientar estrategias comerciales específicas.

# TODO — Implementación técnica

## Modelado de datos

Los datos fueron importados desde archivos CSV y estructurados bajo un modelo estrella, con el objetivo de garantizar simplicidad, rendimiento y consistencia en los cálculos.

### Proceso de modelado
- Importación de datasets de ventas, metas y dimensiones (clientes, productos, vendedores, regiones y fechas).
- Construcción de un modelo estrella con:
  - `fact_sales` como tabla de hechos principal.
  - `fact_targets` como tabla de metas mensuales.
  - Tablas de dimensiones independientes para análisis (tiempo, región, producto, vendedor y cliente).
- Implementación de una tabla puente mensual (`dim_month`) para relacionar correctamente las metas mensuales con la dimensión de tiempo, evitando relaciones many-to-many y ambigüedades en los cálculos.
- Configuración de la tabla de fechas (`dim_date`) como tabla calendario oficial del modelo, habilitando funciones de inteligencia de tiempo (MTD, YTD).

### Diseño del modelo
- Todas las relaciones siguen una cardinalidad uno a muchos (1:*), desde dimensiones hacia tablas de hechos.
- Las relaciones utilizan dirección de filtro simple, evitando bucles o efectos colaterales en las métricas.
- El modelo permite filtrar ventas y metas de forma consistente por tiempo, región, vendedor, producto y cliente.

Resultado:
Un modelo legible, escalable y sin relaciones ambiguas, adecuado para análisis ejecutivo y toma de decisiones.

## Medidas DAX

Se desarrollaron medidas DAX orientadas a negocio, priorizando claridad, estabilidad y coherencia bajo distintos filtros.

### KPIs implementados
- Ventas Totales: monto total de ventas realizadas en el período seleccionado.
- Ventas MTD (Month-to-Date): ventas acumuladas desde el inicio del mes hasta la fecha.
- Ventas YTD (Year-to-Date): ventas acumuladas desde el inicio del año.
- Meta Mensual: objetivo de ventas definido a nivel mensual y regional.
- Variación vs Meta: diferencia absoluta entre ventas realizadas y la meta establecida.
- % Avance vs Meta: nivel de cumplimiento de la meta, expresado como porcentaje.
- Clientes con Compra: número de clientes únicos que realizaron al menos una compra en el período.
- Salidas (Unidades): volumen total de unidades vendidas.

Las medidas fueron diseñadas para responder correctamente a filtros por tiempo, región, vendedor, producto y cliente, manteniendo consistencia entre vistas.

## Validación

Antes de la construcción del dashboard final, se realizó un proceso de validación para asegurar la confiabilidad de los resultados.

### Pruebas realizadas
- Verificación de totales correctos, comparando medidas contra sumatorias directas de los datos.
- Revisión de coherencia entre KPIs, confirmando que métricas derivadas (MTD, YTD, variaciones y porcentajes) se comportan correctamente a través del tiempo.
- Pruebas de filtrado por mes, región, vendedor y producto, asegurando que:
  - Las ventas respondan correctamente a los filtros.
  - Las metas se mantengan consistentes según su nivel de definición (mensual y regional).
  - Ningún filtro genere valores en blanco o resultados inconsistentes.

Resultado:  
Las métricas son estables, confiables y coherentes bajo distintos escenarios de análisis, garantizando la calidad del dashboard para uso ejecutivo.

## Visualización y UX

El dashboard fue diseñado con un enfoque ejecutivo, priorizando claridad, rapidez de lectura y coherencia visual, de modo que los principales indicadores puedan interpretarse sin necesidad de explicación adicional.

### Diseño del dashboard

Se definió un layout de una sola página estructurado en zonas claramente diferenciadas:

- Fila superior: KPIs principales que resumen el estado general del desempeño comercial.
- Zona central: visualizaciones de tendencia y comparación que explican la evolución de las ventas y su relación con las metas.
- Zona lateral: vista detallada mediante una matriz con capacidad de drill-down, permitiendo profundizar el análisis sin sobrecargar la vista principal.

Se utilizó una paleta de colores corporativa y sobria, donde:
- El azul representa las ventas realizadas.
- El gris representa las metas.
- El verde y rojo se emplean de forma semántica para indicar desempeño positivo o negativo.

La jerarquía visual dirige la atención del usuario desde los KPIs hacia las tendencias y, finalmente, hacia el detalle.


### Visualizaciones

El dashboard incluye las siguientes visualizaciones clave:

- KPI Cards:  
  - Ventas Totales  
  - Meta Mensual  
  - % Avance vs Meta  
  - Variación vs Meta  

- Gráfico de barras: comparación mensual de Ventas Totales vs Meta Mensual.

- Gráfico de línea: ventas acumuladas dentro del mes (MTD), permitiendo evaluar el ritmo de ventas.

- Gráficos de barras:  
  - Ventas Totales por Región  
  - Ventas Totales por Vendedor  

- Matriz con drill-down: desglose por región y vendedor, incluyendo métricas de ventas, variación y porcentaje de avance.

Cada visual responde a una pregunta de negocio específica, evitando redundancias o saturación visual.

### Filtros

Se incorporaron segmentadores para facilitar el análisis interactivo:

- Fecha: selección por rango de fechas.
- Región
- Vendedor
- Producto / Categoría

Los filtros afectan de forma coherente a todas las visualizaciones, manteniendo la consistencia entre ventas, metas y métricas derivadas.

### Resultado

El dashboard es:
- Intuitivo y usable sin explicación previa.
- Rápido en la interacción y respuesta a filtros.
- Adecuado para seguimiento ejecutivo del desempeño comercial y toma de decisiones.

## Review — Calidad y narrativa

Una vez completada la construcción del dashboard, se realizó una fase de revisión enfocada en asegurar que la solución no solo sea técnicamente correcta, sino también clara, coherente y útil desde una perspectiva de negocio.

---

### Storytelling

Mensaje principal del dashboard  
El dashboard comunica de forma inmediata el estado general del desempeño comercial, mostrando el nivel de avance de ventas frente a las metas establecidas y su evolución a lo largo del tiempo.

A partir de los KPIs y visualizaciones principales, se identifica que el desempeño de ventas supera de manera consistente los objetivos definidos, con un comportamiento estable y positivo en el período analizado.

Decisiones que habilita  
La información presentada permite:
- Evaluar rápidamente el cumplimiento de las metas comerciales.
- Identificar regiones y vendedores con mayor o menor contribución al total de ventas.
- Detectar desviaciones en el ritmo de ventas mediante el seguimiento acumulado mensual (MTD).
- Analizar el desempeño por producto o categoría para apoyar decisiones comerciales específicas.

Alertas o insights visibles  
El diseño del dashboard permite identificar de forma inmediata:
- Metas que pueden estar subestimadas frente al desempeño real observado.
- Diferencias relevantes de rendimiento entre regiones y vendedores.
- Patrones operativos consistentes en el comportamiento mensual de las ventas.

Estos insights son visibles sin necesidad de análisis adicional o explicaciones técnicas.

---

### 🧼 Optimización visual

Durante la revisión se verificó que:
- Los campos técnicos no relevantes para el usuario final fueron ocultados.
- Los formatos numéricos (moneda, porcentaje y unidades) son consistentes en todo el dashboard.
- Los títulos de los visuales son claros y están orientados a negocio.
- El uso de colores condicionales facilita la interpretación del desempeño sin sobrecargar la vista.

---

### 📱 Usabilidad

El dashboard fue evaluado desde el punto de vista del usuario final, asegurando que:
- La información sea legible en una pantalla estándar sin necesidad de zoom.
- La disposición de los elementos evite saturación visual.
- Se mantenga consistencia en colores, tipografías y estilos.
- Las interacciones y filtros respondan de forma rápida y predecible.

Resultado:  
Un dashboard usable, coherente y alineado a un contexto ejecutivo, listo para apoyar la toma de decisiones.

## 🟦 Done — Entrega y portafolio

El proyecto se encuentra finalizado y listo para su revisión como pieza de portafolio.

### Entregables
- Archivo Power BI (`.pbix`) con el dashboard interactivo.
- Datasets utilizados en formato CSV.
- Capturas del dashboard final.
- Documentación completa del proyecto en este repositorio.

### Estado
- Métricas y visualizaciones validadas.
- Dashboard usable sin explicación adicional.
- Versión de datos simulados y anonimizada para fines de demostración.

Este proyecto fue desarrollado como un ejercicio práctico basado en un caso real de negocio, con enfoque en análisis de datos, Business Intelligence y diseño orientado a usuarios ejecutivos.

<img width="1455" height="836" alt="image" src="https://github.com/user-attachments/assets/e452e6bc-6342-478a-b293-06d00d371b99" />


