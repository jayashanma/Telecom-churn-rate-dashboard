# Tableau Public: rebuild the Overview and publish (Standard task 2)

Needs a free Tableau Public account (any personal email; no school or work email). Download Tableau Public Desktop (free) from public.tableau.com. I cannot publish to Tableau for you; I prepared the data and the steps.

## 1. Connect
1. Open Tableau Public > Connect > **Text file** > `tableau/Tableau_Data.csv` (7,043 rows).
2. In the data pane check: `tenure`, `MonthlyCharges`, `TotalCharges`, `ChurnFlag`, `MonthlyRevenueAtRisk` are numbers; the rest are text.

## 2. Calculated fields (Analysis > Create Calculated Field)
- **Customers** = `COUNT([customerID])`
- **Churned Customers** = `SUM([ChurnFlag])`
- **Churn Rate** = `SUM([ChurnFlag]) / COUNT([customerID])`  (format: percentage, 1 decimal)
- **Monthly Revenue at Risk** = `SUM([MonthlyRevenueAtRisk])`
Checks with no filter: 7,043 / 1,869 / 26.5% / 139,131.

## 3. Sheets (one worksheet each)
1. **KPI Customers**, **KPI Churned**, **KPI Churn Rate**, **KPI Revenue**: each measure dragged to Text. Format numbers.
2. **Churn by Tenure**: Columns `TenureBand`, Rows `Churn Rate`. Sort bands 0-12, 13-24, 25-48, 49-72 (Sort > Manual).
3. **Revenue by Tenure**: Columns `TenureBand`, Rows `Monthly Revenue at Risk`.
4. **Churn Split**: Pie or donut of `Churn` by `Customers` (Marks: Pie; Color = Churn).
5. Filters: put `Contract`, `InternetService`, `PaymentMethod`, `SeniorCitizen` on Filters of one sheet, show filter, apply to all sheets (Apply to Worksheets > All Using This Data Source).

## 4. Dashboard (match the Power BI look)
1. New dashboard, Size: Fixed, 1280 x 720.
2. Colours: background `#FBF4DC`, navy `#1F3A5F`, rust `#C0583B` for churn and revenue, amber `#E0A526`. Font: Segoe UI (Format > Font).
3. Layout: top title bar "ConnectTel Customer Churn Dashboard"; left column with the four filters; four KPI sheets in a row; Churn Split, Churn by Tenure and Revenue by Tenure below. Use Tiled layout and inner/outer padding of 8-16 so nothing overlaps.
4. **Filter actions** (Dashboard > Actions > Add Action > Filter): Source = Churn by Tenure, Target = the other sheets, Run on **Select**, clearing the selection **Show all values**. Add a second one from Churn Split to the tenure sheets. Test by clicking a bar: other sheets must change.

## 5. Publish
1. File > Save to Tableau Public As... > sign in > name it `ConnectTel Churn Overview`.
2. The browser opens the public page. Copy the URL and paste it in `README.md` under "Tableau link". The workbook is public by design.
3. Open the link in a private window to check it works.
