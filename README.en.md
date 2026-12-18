# Sales Plan vs. Actual Dashboard | Power BI

[Русская версия](README.md)

I built an interactive Power BI dashboard to help sales managers compare actual revenue with targets, see when performance fell short, and break down results by sales manager. The report uses synthetic training data and displays monetary amounts in Uzbek soums (UZS).

![Power BI dashboard showing sales KPIs, monthly actuals versus targets, and results by manager](report-preview.png)

## Results on the demo data

| Actual revenue, UZS | Target revenue, UZS | Target attainment | Variance, UZS |
| ---: | ---: | ---: | ---: |
| 3,575,394,500 | 10,206,000,000 | 35.03% | −6,630,605,500 |

The dashboard shows monthly actuals alongside the targets. Use the month and manager slicers to inspect a period or an individual manager. The manager table shows actual revenue, target revenue, target attainment, and the variance. The reset button clears both slicers.

## Data preparation and modeling

- Used Power Query to assign data types, standardize sales channel names, and remove duplicate records. The cleaned dataset contains 720 unique sales from 728 source rows.
- Connected the sales and target tables to a shared calendar and manager table. Connected customer and product lookups to the sales table.
- Calculated revenue by multiplying quantity by unit price and applying the discount. A blank discount is treated as zero.

## DAX measures

The report interface and the model’s field names use Russian. Each formula is defined as a separate measure in the [Power BI report](sales-plan-vs-actual-2025.pbix).

### Actual revenue

```dax
Выручка =
SUMX(
    'Продажи',
    'Продажи'[Количество] * 'Продажи'[Цена] * (1 - 'Продажи'[Скидка])
)
```

### Target revenue

```dax
Плановая выручка = SUM('План'[План выручки])
```

### Target attainment

```dax
Выполнение плана = DIVIDE([Выручка], [Плановая выручка])
```

The measure is formatted as a percentage. `DIVIDE` returns a blank when the target is zero or blank. [Microsoft Learn](https://learn.microsoft.com/dax/divide-function-dax)

### Variance to target

```dax
Отклонение от плана = [Выручка] - [Плановая выручка]
```

## Open the report

1. Download the [Power BI report](sales-plan-vs-actual-2025.pbix) and open it in Power BI Desktop.
2. To refresh the data, download the [Excel workbook](Power_BI_Training_Sales.xlsx). In Power BI Desktop, go to **File → Options and settings → Data source settings** and point the Excel source to the downloaded workbook.
