## Data Dictionary

A continuación se describen las tablas y campos utilizados en el proyecto, así como su propósito dentro del modelo de datos.

---

### fact_sales (Tabla de hechos — Ventas)

| Campo | Descripción |
|------|------------|
| SaleID | Identificador único de la transacción de venta. |
| Date | Fecha en la que se realizó la venta. |
| ClientID | Identificador del cliente asociado a la venta. |
| ProductID | Identificador del producto vendido. |
| SellerID | Identificador del vendedor responsable de la venta. |
| RegionID | Identificador de la región donde se realizó la venta. |
| Units | Número de unidades vendidas en la transacción. |
| Amount_MXN | Monto total de la venta en moneda local (MXN). |
| DiscountPct | Porcentaje de descuento aplicado a la venta. |
| Status | Estado de la transacción (por ejemplo, completada o cancelada). |

---

### fact_targets (Tabla de hechos — Metas)

| Campo | Descripción |
|------|------------|
| MonthStart | Fecha correspondiente al inicio del mes de la meta. |
| YearMonth | Clave mensual en formato YYYY-MM. |
| RegionID | Identificador de la región a la que aplica la meta. |
| TargetAmount_MXN | Meta de ventas establecida para el mes y región. |

---

### dim_date (Dimensión — Tiempo)

| Campo | Descripción |
|------|------------|
| Date | Fecha calendario. |
| Year | Año calendario. |
| Month | Número de mes (1–12). |
| MonthName | Nombre abreviado del mes. |
| Quarter | Trimestre del año. |
| Week | Número de semana del año. |
| YearMonth | Clave mensual en formato YYYY-MM. |

---

### dim_month (Dimensión — Mes)

Tabla puente utilizada para relacionar correctamente las metas mensuales con la dimensión de tiempo.

| Campo | Descripción |
|------|------------|
| MonthStart | Primer día del mes. |
| Year | Año calendario. |
| Month | Número de mes. |
| YearMonth | Clave mensual (YYYY-MM). |

---

### dim_client (Dimensión — Clientes)

| Campo | Descripción |
|------|------------|
| ClientID | Identificador único del cliente. |
| ClientName | Nombre del cliente. |
| Segment | Segmento del cliente (por ejemplo, Consumer, SMB, Enterprise). |

---

### dim_product (Dimensión — Productos)

| Campo | Descripción |
|------|------------|
| ProductID | Identificador único del producto. |
| ProductName | Nombre del producto. |
| Category | Categoría del producto. |
| BasePrice_MXN | Precio base de referencia del producto. |

---

### dim_seller (Dimensión — Vendedores)

| Campo | Descripción |
|------|------------|
| SellerID | Identificador único del vendedor. |
| SellerName | Nombre del vendedor. |
| Channel | Canal de venta asociado al vendedor. |

---

### dim_region (Dimensión — Regiones)

| Campo | Descripción |
|------|------------|
| RegionID | Identificador único de la región. |
| RegionName | Nombre de la región. |
