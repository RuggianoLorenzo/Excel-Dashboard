[README.md](https://github.com/user-attachments/files/35094811/README.md)
# Excel Sales Dashboard

An interactive Microsoft Excel dashboard for exploring a dataset of **1,500 sales records**. The project combines PivotTables, PivotCharts, slicers and a timeline to analyze sales trends, compare regional performance and identify top customers.

## Dashboard features

- **Sales over time:** monthly sales totals broken down by product.
- **Sales by region:** comparison of total sales across geographical regions.
- **Top 5 customers:** customers ranked by total sales value.
- **Interactive filters:** slicers for product, customer type and payment method, plus a timeline based on order date.

## Excel tools used

- Excel Tables to organize the source data.
- PivotTables to aggregate and summarize sales records.
- PivotCharts to visualize trends and comparisons.
- Slicers and a timeline to explore selected categories and periods.

## Available versions

The repository includes two layouts built from the same dataset and analytical structure. Choose the arrangement that best suits your preferred viewing format.

| Workbook | Dashboard layout |
| --- | --- |
| [Product-Sales-Region-Dashboard.xlsx](./Product-Sales-Region-Dashboard.xlsx) | Three charts arranged side by side for a compact overview. |
| [Product-Sales-Region-Dashboard (V2).xlsx](./Product-Sales-Region-Dashboard%20%28V2%29.xlsx) | A larger time-series chart on the left, with regional sales and top customers stacked on the right. |

## How to use

1. Download either `.xlsx` workbook from this repository.
2. Open it in the desktop version of Microsoft Excel.
3. Select the **Dashboard** worksheet.
4. Use the **Product**, **CustomerType** and **PaymentMethod** slicers to explore the data.
5. Adjust the **OrderDate** timeline to select a reporting period.
6. Clear the filter selections to return to the full view.

The dashboard is designed for interactive use in Excel. The GitHub file preview does not provide the workbook's interactive controls.

## Workbook structure

| Worksheet | Contents |
| --- | --- |
| `Dashboard` | Main dashboard with charts and interactive controls. |
| `TotaleSales_TimeLine` | PivotTable and chart showing sales over time by product. |
| `Graph2` | PivotTable and chart comparing sales by region. |
| `Graph3` | PivotTable and chart identifying the top five customers. |
| `Sheet1` | Source dataset containing 1,500 sales records. |

## Author

[Lorenzo Ruggiano](https://github.com/RuggianoLorenzo)
