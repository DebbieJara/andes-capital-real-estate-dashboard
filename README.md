# Andes Capital: Real Estate Commercial Performance Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-217346?style=flat&logo=microsoft&logoColor=white)

**Business question:** Andes Capital is a real estate company operating in Mexico City and Bogotá, selling three property types (House, Apartment, and Commercial) through two sales channels (Broker and Direct). The data existed at the transactional level, but there was no consolidated analytical view to answer strategic questions: which segments generate the most value, is the business growing sustainably, and do customers return after their first purchase?

## Context

This project builds a three-page executive dashboard (Overview, Commercial Analysis, and Cohort Analysis) on top of a star-schema data model.

## Process

### Data validation and cleaning

Data types, null values, and duplicates were validated across all three tables and their primary keys.

- No null values in any of the three tables.
- Decimal separator error: the `porcentaje_comision` column in the fact table was being interpreted with the wrong regional separator, distorting the data. Corrected in Power Query.
- Unpromoted headers: the `dim_clientes` table didn't have its headers promoted, so "Use first row as headers" was applied.
- Duplicate check: `id_cliente` and `id_propiedad` show no duplicates in their dimension tables. Multiple sales associated with the same property were found; these were validated as legitimate resales (distinct dates, customers, and prices), not a load error.

### Calendar table (dim_fecha)

Built directly in DAX using `CALENDAR` wrapped in `ADDCOLUMNS`, with the range generated dynamically using `MIN` and `MAX` over the sales dates, so the table adjusts automatically if the dataset changes. Added columns: Year, Month, Month Number, and Year-Month.

Result: 731 rows, covering every day of 2023 and 2024 (including the leap year), including days with no sales to properly support time intelligence functions.

### Data model: star schema

`hecho_ventas_propiedades` as the central table, connected to `dim_propiedades`, `dim_fecha`, and `dim_clientes` via 1:* relationships, single filter direction, and all relationships active. Each dimension connects its primary key to the corresponding foreign key in the transactional table, avoiding ambiguity between dimensions connected to the same fact.

## Key findings

### Business performance

- Total revenue of $6.01 billion across 8,500 sales.
- Average ticket of $707,353 and $200.63 million in total commission.
- YoY growth of 11.14% between 2023 and 2024.

### Geographic performance

Mexico City leads with $3.24 billion vs. $2.77 billion in Bogota.

### Participation by category

- Leading property type (House): 37.26% participation, $2.24 billion.
- Leading channel (Broker): 72.85% participation, $4.38 billion.
- Leading segment (First-time buyer): 62.93% participation, $3.78 billion, well above Investor ($1.47 billion) and High Net Worth ($0.76 billion) combined.

### Customer recurrence

77.12% aggregate recurrence in the cohort matrix, though this figure mixes cohorts with different maturation times: more recent cohorts haven't had enough time to reach the same repurchase level as older ones.

## Insights and recommendations

- The reliance on the First-time buyer segment as the leader reveals low loyalty among higher-value segments (Investor and High Net Worth). Designing incentives to scale activity in these segments, such as seasonal commission discounts or privileged access to property portfolios, could help close that gap.
- Broker's dominance over Direct could reflect greater customer trust in an intermediated transaction, pointing to an opportunity to strengthen the Direct channel's customer experience.
- The 77% recurrence rate is encouraging, but not comparable across cohorts without normalizing for maturation time. It's best to wait until recent cohorts reach the same maturation time as older ones before drawing definitive conclusions about retention.

## Technical details

### DAX measures

**Base measures**

| Measure | Logic |
|---|---|
| Total Revenue | SUM over `precio_venta` |
| Sales Count | COUNTROWS over the fact table |
| Average Ticket | Total Revenue divided by Sales Count |
| Total Commission | SUM over `monto_comision` |
| Total Revenue (Peak, Trough, Current) | MAXX/MINX over ALL('dim_fecha'[Año-Mes]) to isolate the highest- and lowest-revenue months, also showing the most recent month |

**Bug found:** when calculating Total Revenue, `precio_venta` appeared as text. The cause was that correcting `porcentaje_comision` in the cleaning step accidentally removed Power Query's automatic type conversion step, which also affected `monto_comision` and `fecha_venta`. Resolved by manually reassigning the correct data types to all three columns.

**Participation measures (filter context)**

| Measure | Logic |
|---|---|
| Revenue share by property type | CALCULATE + ALL over `tipo_propiedad`, denominator without category filter |
| Revenue share by sales channel | CALCULATE + ALL over `canal_venta`, denominator without category filter |
| Revenue share by customer segment | CALCULATE + ALL over `segmento_comprador`, denominator without category filter |

Each participation measure only produces variable results when analyzed alongside its own dimension; combined with a different dimension, the result is 100% by design, since the filter the measure releases isn't active in that context. Validated that the sum of percentages by category approaches 100% in each case.

**Time intelligence**

`dim_fecha` was marked as the official date table using the Date column. From there:

- YTD Sales: TOTALYTD over Total Revenue.
- Prior Year Sales: CALCULATE combined with SAMEPERIODLASTYEAR.
- YoY Growth: difference between Total Revenue and Prior Year Sales, divided by Prior Year Sales.

**Bug 1:** for 2023, YoY Growth returned Infinity because no 2022 data exists for comparison. Resolved by wrapping the formula in IF combined with ISBLANK, so the measure doesn't calculate anything without a valid comparison year.

**Bug 2:** the Total row in any table using YoY Growth showed an incorrect value (111.14%), because SAMEPERIODLASTYEAR behaves differently when no specific year filter is active, mixing data from both years. This was determined to be a display limitation, not a formula error, so the fix was to hide the Total row in the relevant visual, rather than altering the measure's logic.

**Cohort columns**

Per project requirements, these were built as calculated columns (not measures) in `hecho_ventas_propiedades`, since they need to stay fixed per customer regardless of the report's filter context.

- First purchase per customer: MIN and ALLEXCEPT wrapped in CALCULATE, to get the minimum purchase date within each customer's rows.
- Cohort Month: FORMAT over First purchase per customer, converted to YYYY-MM format.
- Sale Month: FORMAT applied over `fecha_venta`, to get the month of each individual transaction.

Validation: filtered by customer CUST00003, with 6 transactions between 2023 and 2024. Confirmed that Cohort Month stayed fixed at 2023-03 across all 6 rows, while Sale Month varied according to each transaction's actual date, confirming the expected behavior of a calculated column vs. a measure.

### Dataset

The source data is embedded within this project's `.pbix` file. The `.pbix` file itself is not included directly in this repository due to file size; it's available here: [View on Google Drive](https://drive.google.com/file/d/19oRrpHUP8oChtx3x_ZC1g_-RV7hY1ZWn/view?usp=drive_link)

| Table | Description |
|---|---|
| hecho_ventas_propiedades | Sales transactions: price, customer, property, channel, commission, date |
| dim_clientes | Buyer segment, customer country and city |
| dim_propiedades | Property type, neighborhood, size, listed price, and category |
| dim_fecha | Calendar table dynamically generated in DAX (731 rows) |

## Dashboard

![Executive Overview](images/dashboard_overview_ejecutivo.png)

Top 5 KPIs, revenue by city, monthly trend 2023-2024.

![Commercial Analysis](images/dashboard_analisis_comercial.png)

Revenue by property type, sales channel, customer segment, and table with conditional formatting.

![Cohort Analysis](images/dashboard_analisis_cohortes.png)

Monthly cohort matrix, January 2023 to December 2024.

![DAX measures panel](images/panel_medidas_dax.png)

![Relational model view](images/vista_modelo_relacional.png)

## Next steps

- Normalize the cohort matrix by size and maturation time for a more precise retention analysis.
- Break down YoY growth by city to identify whether Mexico City and Bogotá grow at different rates.
- Incorporate profitability analysis by property type in addition to revenue, to evaluate efficiency, not just volume.

## Tools

Power BI Desktop · DAX · Power Query

## Repository structure

```text
andes-capital-real-estate-dashboard/
├── README.md
└── images/
    ├── dashboard_overview_ejecutivo.png
    ├── dashboard_analisis_comercial.png
    ├── dashboard_analisis_cohortes.png
    ├── panel_medidas_dax.png
    └── vista_modelo_relacional.png
```

---

By Deborah Jara | Business Intelligence · Data Analytics | Mexico
[LinkedIn](https://www.linkedin.com/in/deborahjara) · [GitHub](https://github.com/DebbieJara)
