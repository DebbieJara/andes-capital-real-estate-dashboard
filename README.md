# 🏠 Andes Capital: Real Estate Commercial Performance Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-black?style=flat)

## 📌 Descripción
Dashboard ejecutivo de desempeño comercial para Andes Capital, empresa 
inmobiliaria con operaciones en Ciudad de México y Bogotá. El proyecto 
transforma datos transaccionales de venta en visualizaciones ejecutivas 
que permiten analizar ingresos, comportamiento de clientes y recurrencia 
de compra para apoyar decisiones estratégicas.

Herramientas: Power BI Desktop · DAX · Power Query

## 🏢 Contexto del negocio
Andes Capital es una empresa inmobiliaria con operaciones en Ciudad de 
México y Bogotá que comercializa tres tipos de propiedad (Casa, 
Departamento y Comercial) a través de dos canales de venta (Corredor y 
Directo).

La información existía a nivel transaccional, pero no había una visión 
analítica consolidada que permitiera responder preguntas estratégicas 
sobre qué segmentos generaban más valor, si el negocio crecía de forma 
sostenible, o si los clientes volvían a comprar después de su primera 
transacción.

Este proyecto construye un dashboard ejecutivo de tres vistas (Overview, 
Análisis Comercial y Análisis de Cohortes) sobre un modelo de datos en 
esquema estrella.

## 🧹 Validación y limpieza de datos
Se validaron tipos de datos, valores nulos y duplicados en las tres 
tablas y sus llaves primarias.

- **Sin valores nulos** en ninguna de las tres tablas.
- **Error de separador decimal:** la columna `porcentaje_comision` en la 
  tabla de hechos se interpretaba con el separador regional incorrecto, 
  distorsionando la visualización de los datos. Se corrigió el tipo de 
  dato en Power Query.
- **Encabezados sin promover:** la tabla `dim_clientes` no tenía sus 
  encabezados promovidos, por lo que se aplicó "Usar primera fila como 
  encabezado".
- **Verificación de duplicados:** `id_cliente` e `id_propiedad` no 
  presentan duplicados en sus tablas de dimensión. Sí se encontraron 
  múltiples ventas asociadas a la misma propiedad; se validó que 
  correspondieran a fechas, clientes y precios distintos, confirmando 
  que se trata de reventas legítimas y no de un error de carga.

## 📅 Tabla calendario (dim_fecha)
Se construyó `dim_fecha` directamente en DAX usando `CALENDAR` envuelta 
en `ADDCOLUMNS`, con el rango generado dinámicamente mediante `MIN` y 
`MAX` sobre las fechas de venta, para que la tabla se ajuste 
automáticamente si el dataset cambia. Se agregaron las columnas Año, 
Mes, Número de mes y Año-Mes.

Resultado: 731 filas, correspondientes a los días de 2023 y 2024 
(incluyendo el año bisiesto), incluyendo días sin ventas para soportar 
correctamente las funciones de inteligencia de tiempo.

## 🧩 Modelo de datos: esquema estrella
`hecho_ventas_propiedades` como tabla central, conectada a 
`dim_propiedades`, `dim_fecha` y `dim_clientes` mediante relaciones 
1:*, dirección de filtro única y todas las relaciones activas. Cada 
dimensión conecta su llave primaria con la llave foránea correspondiente 
en la tabla transaccional, evitando ambigüedad entre dimensiones 
conectadas al mismo hecho.

## 🧮 Medidas DAX

### Medidas base
| Medida | Lógica |
|---|---|
| Ingreso Total | `SUM` sobre `precio_venta` |
| Cantidad de Ventas | `COUNTROWS` sobre la tabla de hechos |
| Ticket Promedio | División entre Ingreso Total y Cantidad de Ventas |
| Comisión Total | `SUM` sobre `monto_comision` |
| Ingreso Total (Pico, Valle, Actual) | `MAXX`/`MINX` sobre `ALL('dim_fecha'[Año-Mes])` para aislar el mes con mayor y menor ingreso, mostrando también el mes más reciente |

**Bug encontrado:** al calcular Ingreso Total, `precio_venta` aparecía 
en formato de texto. La causa fue que al corregir `porcentaje_comision` 
en el Paso 1, se eliminó sin querer el paso automático de conversión de 
tipos de Power Query, lo que también afectó a `monto_comision` y 
`fecha_venta`. Se resolvió reasignando manualmente los tipos de dato 
correctos a las tres columnas.

### Medidas de participación (contexto de filtro)
| Medida | Lógica |
|---|---|
| Participación de ingresos por tipo de propiedad | `CALCULATE` + `ALL` sobre `tipo_propiedad`, denominador sin filtro de categoría |
| Participación de ingresos por canal de venta | `CALCULATE` + `ALL` sobre `canal_venta`, denominador sin filtro de categoría |
| Participación de ingresos por segmento de cliente | `CALCULATE` + `ALL` sobre `segmento_comprador`, denominador sin filtro de categoría |

Se identificó que cada medida de participación solo produce resultados 
variables cuando se analiza junto a su propia dimensión; combinada con 
una dimensión distinta, el resultado es 100% por diseño, ya que el 
filtro que la medida libera no está activo en ese contexto. Se validó 
que la suma de porcentajes por categoría se acercara a 100% en cada caso.

### Inteligencia de tiempo
Se marcó `dim_fecha` como tabla de fechas oficial usando la columna 
`Date`. A partir de ahí:

- **Ventas YTD:** `TOTALYTD` sobre Ingreso Total.
- **Ventas Año Anterior:** `CALCULATE` junto con `SAMEPERIODLASTYEAR`.
- **Crecimiento YoY:** diferencia entre Ingreso Total y Ventas Año 
  Anterior, dividida entre Ventas Año Anterior.

**Bug 1:** para 2023, Crecimiento YoY devolvía Infinito porque no 
existen datos de 2022 para comparar. Se resolvió envolviendo la fórmula 
en `IF` junto con `ISBLANK`, de forma que la medida no calcule nada sin 
un año de comparación válido.

**Bug 2:** la fila de Total en cualquier tabla que usara Crecimiento YoY 
mostraba un valor incorrecto (111.14%), debido a que `SAMEPERIODLASTYEAR` 
se comporta distinto cuando no hay un filtro de año específico activo, 
mezclando datos de ambos años. Se determinó que no era un error de la 
fórmula sino una limitación de presentación, así que la solución fue 
ocultar la fila de Total en el visual correspondiente, en vez de alterar 
la lógica de la medida.

### Columnas de cohorte
Por requisito del proyecto, estas se construyeron como **columnas 
calculadas** (no medidas) en `hecho_ventas_propiedades`, ya que deben 
permanecer fijas por cliente sin importar el contexto de filtro del 
reporte.

- **Primera compra por cliente:** `MIN` y `ALLEXCEPT` envueltas en 
  `CALCULATE`, para obtener la fecha mínima de compra dentro de las 
  filas de cada cliente.
- **Mes Cohorte:** `FORMAT` sobre Primera compra por cliente, convertido 
  a formato YYYY-MM.
- **Mes Venta:** `FORMAT` aplicado sobre `fecha_venta`, para obtener el 
  mes de cada transacción individual.

**Validación:** se filtró por el cliente CUST00003, con 6 transacciones 
entre 2023 y 2024. Se confirmó que Mes Cohorte se mantuvo fijo en 
2023-03 en las 6 filas, mientras que Mes Venta varió según la fecha real 
de cada transacción, confirmando el comportamiento esperado de una 
columna calculada frente a una medida.

![Panel de medidas DAX](images/panel_medidas_dax.png)
![Vista de modelo relacional](images/vista_modelo_relacional.png)

## 🔍 Hallazgos Principales

**Desempeño general**
- Ingreso total de $6.01 mil millones a través de 8,500 ventas
- Ticket promedio de $707,353 y $200.63 millones en comisión total
- Crecimiento YoY de 11.14% entre 2023 y 2024

**Desempeño geográfico**
- Ciudad de México lidera con $3.24 mil millones frente a los $2.77 mil 
  millones de Bogotá

**Participación por categoría**
- Tipo de propiedad líder (Casa): 37.26% de participación, $2.24 mil 
  millones
- Canal líder (Corredor): 72.85% de participación, $4.38 mil millones
- Segmento líder (Primera vez): 62.93% de participación, $3.78 mil 
  millones, muy por encima de Inversionista ($1.47 mil millones) y 
  Alto patrimonio ($0.76 mil millones) combinados

**Recurrencia de clientes**
- 77.12% de recurrencia agregada en la matriz de cohortes, aunque este 
  dato mezcla cohortes con distinto tiempo de maduración: las cohortes 
  más recientes aún no han tenido tiempo suficiente para alcanzar el 
  mismo nivel de recompra que las más antiguas

## 💡 Insights accionables
- La dependencia del segmento Primera vez como líder revela poca 
  fidelización de los segmentos de mayor valor (Inversionista y Alto 
  patrimonio)
- El dominio de Corredor sobre Directo podría reflejar mayor confianza 
  del cliente en una transacción intermediada, lo cual señala una 
  oportunidad de mejora en la experiencia del canal Directo
- El 77% de recurrencia es alentador, pero no comparable entre cohortes 
  sin normalizar por tiempo de maduración

## 🎯 Recomendaciones estratégicas
- Diseñar incentivos para escalar la actividad de los segmentos 
  Inversionista y Alto patrimonio, por ejemplo descuentos de comisión en 
  temporadas específicas o acceso privilegiado a portafolios de 
  propiedades
- Fortalecer el canal Directo mejorando la experiencia y el 
  acompañamiento al cliente, para cerrar la brecha frente a Corredor
- Esperar a que las cohortes recientes alcancen el mismo tiempo de 
  maduración que las más antiguas antes de sacar conclusiones 
  definitivas sobre retención

## 📊 Dashboard

### Overview Ejecutivo
![Overview Ejecutivo](images/dashboard_overview_ejecutivo.png)
5 KPIs principales, ingreso por ciudad, tendencia mensual 2023-2024.

### Análisis Comercial
![Análisis Comercial](images/dashboard_analisis_comercial.png)
Ingreso por tipo de propiedad, canal de venta, segmento de cliente, y 
tabla con formato condicional.

### Análisis de Cohortes
![Análisis de Cohortes](images/dashboard_analisis_cohortes.png)
Matriz de cohortes mensual, enero 2023 a diciembre 2024.

## 📂 Dataset
Los datos originales están embebidos dentro del archivo `.pbix` de este 
repositorio; no se distribuyen como archivos CSV/Excel separados.

| Tabla | Descripción |
|---|---|
| `hecho_ventas_propiedades` | Transacciones de venta: precio, cliente, propiedad, canal, comisión, fecha |
| `dim_clientes` | Segmento de comprador, país y ciudad del cliente |
| `dim_propiedades` | Tipo, barrio, tamaño, precio publicado y categoría de propiedad |
| `dim_fecha` | Tabla calendario generada dinámicamente en DAX (731 filas) |

## 📋 Estructura del Proyecto
1. Limpieza de datos: validación de tipos, nulos y duplicados
2. Creación de tabla calendario: `dim_fecha` con `CALENDAR` y `ADDCOLUMNS`
3. Modelado de datos: esquema estrella con relaciones 1:* activas
4. Creación de medidas: KPIs base, participación, inteligencia de 
   tiempo y columnas de cohorte
5. Estructura del reporte: tres páginas (Overview Ejecutivo, Análisis 
   Comercial, Análisis de Cohortes)

## 🚀 Próximos pasos
- Normalizar la matriz de cohortes por tamaño y tiempo de maduración 
  para un análisis de retención más preciso
- Desglosar el crecimiento YoY por ciudad para identificar si Ciudad de 
  México y Bogotá crecen a tasas distintas
- Incorporar análisis de rentabilidad por tipo de propiedad además de 
  ingreso, para evaluar eficiencia y no solo volumen

## ▶️ Cómo ejecutar
Descarga el archivo `.pbix` de este repositorio y ábrelo en Power BI 
Desktop (versión de escritorio, gratuita).

---

By Deborah Jara | Business Intelligence · Data Analytics | México
[LinkedIn](https://linkedin.com/in/deborahjara) · [GitHub](https://github.com/DebbieJara)
