# BUI Project – Wide World Importers: Sales analysis

Business Intelligence (IT-BUI1-A26), VIA University College. This repository contains the **Sales** part of the group project; the Orders part is in [BUI_Project_WWI](https://github.com/bibek344326-viaSTE/BUI_Project_WWI).

## Contents

| Folder | Content |
|---|---|
| `SSAS_Tabular/` | Visual Studio solution `WWI.slnx` with three Analysis Services Tabular projects (compatibility level 1600) |
| `SSAS_Tabular/WWI_Tabular` | Import model on WideWorldImportersDW (`WWI_Sales_Project`): star schema, hierarchies, partitions, measures, calculated columns and tables, KPIs, Time Intelligence calculation group |
| `SSAS_Tabular/WWI_Tabular_DirectQuery` | DirectQuery model on the `[Cube]` views of WideWorldImportersDW (`WWI_Sales_DirectQuery`) |
| `SSAS_Tabular/WWI_Tabular_Transactional` | Model on the transactional database WideWorldImporters (`WWI_Sales_Transactional`), shaped with Power Query |
| `PowerBI/WWI_SALES_RELATIONAL` | Power BI Report 1 – relational model (Import from WideWorldImportersDW): *Sales Performance Overview* |
| `PowerBI/WWI_SALES_TABULAR` | Power BI Report 2 – live connection to the Tabular model: *Sales Growth & Profitability* and *Sales Mix & Margin Target* |
| `Excel/WWI_Sales_Excel.xlsx` | PivotTables, PivotCharts, KPIs, calculation group, slicer, timeline and dashboard sheet connected live to the Tabular model |
| `AI_Chat_Logs/` | GitHub Copilot logs (VS Code Agent mode + Power BI MCP): 3 sessions, 29 prompts, as PDF, Markdown and JSON |

## How to run

1. Restore `WideWorldImportersDW` and `WideWorldImporters` on SQL Server (instance used: `localhost\SSAS2022`).
2. Open `SSAS_Tabular/WWI.slnx` in Visual Studio 2022 with the Analysis Services extension and deploy each project to an Analysis Services Tabular instance (used: `localhost\SSASTAB2022`).
3. Open the `.pbip` files in Power BI Desktop. Report 1 refreshes from SQL Server; Report 2 connects live to `WWI_Sales_Project`.
4. Open the Excel workbook and choose **Enable Content** / **Data → Refresh All** (requires the deployed Tabular model).

Power BI data caches (`cache.abf`) are not included; the reports load the data when they are opened.
