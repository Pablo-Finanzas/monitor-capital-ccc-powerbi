# Monitor de Capital de Trabajo: Ciclo de Conversión de Efectivo (CCC), Crédito y Pareto ABC

Dashboard ejecutivo desarrollado en **Power BI Desktop** orientado a la gestión financiera de **Tesorería, Capital de Trabajo y Riesgo Crediticio**. El proyecto modela un horizonte operativo de 21 meses (**enero 2025 – septiembre 2026**) para una distribuidora del sector salud y dispositivos médicos, integrando la evolución del **Ciclo de Conversión de Efectivo (CCC)**, la composición del **Capital de Trabajo Neto Operativo (KTNO)**, el *Aging* dinámico de cartera con trazabilidad por *Drill-through*, la clasificación **Pareto ABC (80/20)** de inventarios y la auditoría de pagos a proveedores (**CxP**).

---

## Resumen Ejecutivo y Conciliación Financiera (Corte: 30/09/2026)

Al cierre de septiembre de 2026, el tablero concilia de extremo a extremo un **KTNO de $65.27M MXN** y un **Ciclo de Conversión de Efectivo (CCC) de 134.7 días**, desglosando la presión de liquidez en sus tres componentes operativos:

| Componente de Capital de Trabajo | Saldo al Corte (MXN) | Rotación (Días) | Alerta Operativa Clave |
| :--- | :---: | :---: | :--- |
| **Cuentas por Cobrar (CxC / DSO)** | $49.09M | **82.6** | **30.01%** cartera vencida ($14.73M) |
| **Inventarios (DIO)** | $30.61M | **88.8** | 5 SKUs concentran **51.22%** (`DIO > 360`) |
| **Cuentas por Pagar (CxP / DPO)** | -$14.43M | **-36.6** | Desviación de **-15.2 días** (pago anticipado) |
| **KTNO / CCC Neto** | **$65.27M** | **134.7** | Deterioro severo de liquidez frente a 2025 |

**Lectura de causa raíz:**

1. **Morosidad y excesos de crédito en CxC (DSO: 82.6 días):** La cartera abierta alcanzó **$49.09M MXN**, con **$14.73M (30.01%)** en estatus vencido concentrado principalmente en *Sector Público* y *Hospital Privado*. Tres cuentas clave rebasan su límite autorizado: *Consorcio Hospitalario Metropolitano* (**149.87%** de uso; $3.41M vencido), *Servicios de Salud Estatales Centro* (**119.89%**) e *Instituto Regional de Alta Especialidad* (**105.00%**).
2. **Inmovilización de inventario crítico (DIO: 88.8 días):** El almacén acumula **$30.61M MXN**, pero solo 5 SKUs clase A de especialidad (*Marcapasos Bicameral*, *Stent Coronario*, *Anticuerpo Monoclonal Oncológico*, *Prótesis Total de Rodilla* y *Panel Reactivos PCR*) concentran el **51.22%** del valor total con rotaciones de entre **362.7 y 387.4 días**, elevando el riesgo de obsolescencia y costos de cadena fría.
3. **Fuga de financiamiento en Tesorería (DPO: 36.6 días):** A pesar de contar con plazos contractuales de 45 a 90 días, los pagos a proveedores se ejecutan en promedio **15.2 días antes** del vencimiento —con desviaciones críticas en *Implantes Ortopédicos Suizos* (**-26.3 días**), *Cardiovascular Devices USA* (**-25.3 días**) y *MedTech Innovations GmbH* (**-24.4 días**)—, desperdiciando financiamiento sin costo que reduciría el CCC.

---

## Arquitectura del Reporte

### 1. Resumen Ejecutivo: Ciclo de Conversión de Efectivo (`01 | Resumen CCC`)

![Resumen CCC](imagenes/01_resumen_ccc.png)

* **KPIs de portada:** CCC (`134.7` días), KTNO (`$65.27M`), DSO (`82.6`), DIO (`88.8`) y DPO (`36.6`) actualizables a cualquier cierre mensual mediante segmentador sincronizado (`Fin de mes`).
* **Evolución histórica (2025–2026):** Gráfico combinado de *CCC (días) vs. KTNO (MXN)* y curva de descomposición de *DSO, DIO y DPO* (con interacción desacoplada del filtro de corte) para evidenciar el punto de quiebre operativo en 2026.
* **Composición del KTNO al corte:** Conciliación directa en pesos entre *Saldo CxC* (`$49.09M`), *Inventario Final* (`$30.61M`) y *Saldo CxP* (`$14.43M`).

---

### 2. Gestión de Cartera y Control de Crédito (`02 | Cartera y Crédito`)

![Cartera y Crédito](imagenes/02_cartera_credito.png)

* **KPIs de cobranza y filtros:** Saldo CxC, Cartera Vencida, % Cartera Vencida y DSO segmentables por **Segmento** y **Zona**.
* **Antigüedad y concentración de riesgo:** Gráfico de *Aging Dinámico* con semáforo por tramos (`Vigente`, `1–30`, `31–60`, `61–90` y `> 90 días`) acompañado del desglose de cartera vencida por segmento comercial.
* **Control de Límite de Crédito:** Tabla de auditoría por cliente que contrasta saldo abierto contra línea autorizada, calcula `% Uso de Límite` y alerta en rojo los excesos de crédito; habilitada como punto de entrada al *Drill-through* de facturas.

---

### 3. Inventarios Pareto ABC y Auditoría de Proveedores (`03 | Inventarios y CxP`)

![Inventarios y CxP](imagenes/03_inventarios_cxp.png)

* **KPIs de cadena de suministro y pagos:** Inventario Final, DIO, Saldo CxP, DPO y Desviación de Pago CxP (`-15.2` días), con filtros de **Cadena Fría** y **Línea Terapéutica** sobre el bloque de inventarios.
* **Pareto ABC de Inventarios (80/20):** Gráfico combinado de barras y curva acumulada con línea de corte en **80%** (`Corte Pareto 80%`) para aislar de inmediato los productos que concentran el capital inmovilizado.
* **Tablas operativas con alertas:** *Inventario Crítico (Pareto ABC)* señalando en rojo los SKUs con `DIO > 120 días` y *Auditoría de Pagos a Proveedores (CxP)* comparando *Plazo Pactado* vs. *Días Reales de Pago* para detectar pagos anticipados (`< -10` días).

---

### 4. Detalle de Cartera Abierta — *Drill-through* (`Detalle Facturas`)

![Detalle Facturas](imagenes/04_detalle_facturas.png)

* **Navegación contextual (página oculta):** Accesible mediante clic derecho sobre cualquier cliente de la Página 2 (*Obtener detalles → Detalle Facturas*), heredando automáticamente el corte mensual activo e integrando botón de retorno en el encabezado.
* **Trazabilidad por documento:** Tarjetas de resumen del cliente auditado y tabla *Facturas Abiertas al Corte* ordenada por **Días Vencidos** con formato condicional en rojo para priorizar gestiones de cobranza folio por folio (p. ej., *Consorcio Hospitalario Metropolitano* con vencimientos de hasta `78` días).

---

## Arquitectura del modelo y lógica DAX

### Modelo en esquema de estrella

* **Tablas de hechos:** `Fact_Facturas_CxC`, `Fact_Inventarios`, `Fact_CxP`.
* **Dimensiones:** `Dim_Calendario`, `Dim_Clientes`, `Dim_Productos`, `Dim_Proveedores`.
* **Tablas auxiliares y medidas:** `Dim_Aging`, `_Medidas`.

![Modelo de Datos](imagenes/05_modelo_datos.png)

### Medidas DAX destacadas (organizadas en `_Medidas`)

* **Saldos abiertos al corte (*Events in Progress*):** Reconstrucción dinámica de cuentas por cobrar y por pagar a cualquier fecha histórica de cierre comparando fechas de emisión y liquidación contra el contexto de `Dim_Calendario`.
* **Rotación y Capital de Trabajo (CCC y KTNO):** Cálculo de DSO, DIO, DPO, CCC y KTNO combinando saldos al corte con flujos acumulados (`DATESYTD`) y control de interacciones para mantener intacta la tendencia mensual en la portada ejecutiva.
* **Aging dinámico, crédito y *Drill-through*:** Segmentación de facturas abiertas por tramos de morosidad mediante `Dim_Aging`, control de exceso sobre límite de crédito con iteradores (`SUMX`) y cálculo de `Días Vencidos` por documento neutralizando el filtro de fecha de emisión mediante `REMOVEFILTERS(Dim_Calendario)` e `ISINSCOPE`.
* **Pareto ABC y auditoría de pagos CxP:** Porcentaje acumulado de inventario para clasificación dinámica `A / B / C`, línea de referencia fija (`Corte Pareto 80%`) y cálculo de desviación entre días reales de pago y plazo contractual por proveedor (`AVERAGEX`).

## Exploración y revisión técnica

* **Versión ejecutiva en PDF:** Puedes consultar o descargar el informe completo de 3 páginas directamente en [`Monitor_Capital_Trabajo_CCC.pdf`](<Monitor_Capital_Trabajo_CCC.pdf>).
* **Archivo fuente (`.pbix`):** Disponible bajo solicitud para revisiones técnicas del modelo estrella, transformaciones en Power Query y lógica DAX.

## Herramientas utilizadas

* **Power BI Desktop:** Modelado dimensional en esquema de estrella, DAX avanzado (*Events in Progress*, *Aging*, Pareto ABC), navegación integrada, *Drill-through* y visualización ejecutiva.
* **Power Query:** Limpieza, tipado y normalización de catálogos y tablas transaccionales de cartera, inventarios y proveedores.
* **Microsoft Excel:** Estructuración de la base operativa multianual y conciliación de saldos financieros.

---

> *Las cifras financieras y operativas corresponden a un caso práctico simulado con fines demostrativos de portafolio, estructurado bajo criterios reales de Tesorería, riesgo crediticio y gestión de Capital de Trabajo (KTNO / CCC) en el sector salud y dispositivos médicos.*
