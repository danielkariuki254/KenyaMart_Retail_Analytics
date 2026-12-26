# KenyaMart Retail Analytics

**A retail performance analytics portfolio project by MWENDRIX
Analytics**\
*See Beyond the Numbers.*

![MWENDRIX Analytics](assets/MWENDRIX-Logo.png)

## Project overview

KenyaMart Retail Analytics is an end-to-end business intelligence
project built around a **synthetic retail dataset**. It demonstrates how
raw retail data can be profiled, cleaned, modelled and transformed into
interactive dashboards that help business stakeholders monitor sales,
profitability, customers, products, stores, employees and returns.

The project focuses on answering practical business questions,
identifying data-quality risks and communicating findings in a clear,
decision-oriented format.

> **Dataset notice:** KenyaMart and all associated records in this
> project are fictional/synthetic and are used for portfolio
> demonstration. The findings should not be interpreted as the actual
> performance of a real retailer.

## Business questions addressed

-   How much revenue, discount, cost of goods sold and gross profit does
    the business generate?
-   How do sales and profitability change over time?
-   Which product categories and individual products contribute most to
    revenue and profit?
-   Which customer segments contribute most to sales?
-   How do stores compare in sales, gross profit, margin and target
    achievement?
-   Which employees are associated with the highest sales, invoice
    counts and gross profit?
-   What are the main return reasons, refund amounts and product-return
    patterns?
-   What data-quality issues could affect reporting and business
    decisions?

## Tools and methods

  -----------------------------------------------------------------------
  Tool                                Use in this project
  ----------------------------------- -----------------------------------
  Microsoft Excel                     Source-data review and initial
                                      profiling

  Power Query                         Data cleaning, standardisation,
                                      transformation and validation

  Power BI                            Data modelling, DAX measures,
                                      interactive reports and visual
                                      storytelling
  -----------------------------------------------------------------------

SQL Server was also used during the broader analysis workflow, but SQL
scripts, database backups and SQL-specific materials are intentionally
**not included** in this public repository.

## Project workflow

1.  **Understand the data** --- reviewed the dataset structure, tables,
    fields and business questions.
2.  **Profile data quality** --- checked missing values, duplicates,
    invalid values, consistency and referential integrity.
3.  **Clean and prepare** --- retained raw queries and created cleaned
    versions of the seven business tables.
4.  **Model the data** --- created relationships between fact and
    dimension tables and a date dimension in Power BI.
5.  **Create measures** --- developed reusable DAX measures for sales,
    discounts, costs, profit, margin, units and other report metrics.
6.  **Build the report** --- created a multi-page Power BI report for
    different areas of retail performance.
7.  **Interpret findings** --- documented business observations,
    limitations and recommended areas for further investigation.

## Dataset

The project contains seven core business tables:

  Table               Rows
  ----------- ------------
  Sales             20,001
  Customers          1,200
  Products              38
  Stores                 8
  Employees             40
  Returns              620
  Targets              288
  **Total**     **22,187**

The dataset covers a sales analysis period of 2023--2025. Some return
records have dates in 2026; these were retained as potential late
returns pending business confirmation. The Power BI date dimension was
extended to include those dates.

## Power BI report pages

The report is organised into the following analytical pages:

1.  **Executive Overview** --- headline KPIs and a high-level view of
    business performance.
2.  **Sales Performance** --- sales trends, gross versus net sales,
    payment methods and store contribution.
3.  **Product Analysis** --- category and product revenue, gross profit
    and sales volume.
4.  **Customer Analysis** --- customer-segment contribution, customer
    rankings and customer distribution.
5.  **Store Performance** --- store revenue, gross profit, margins and
    target achievement.
6.  **Employee Performance** --- employee-associated sales, gross
    profit, invoice counts and margins.
7.  **Returns Analysis** --- return reasons, refunds, monthly returns
    and returned products.
8.  **Data Quality** --- documented data-quality findings and their
    treatment.

### Dashboard screenshots

Screenshots are stored in the [`screenshots/`](screenshots/) folder.

  -------------------------------------------------------------------------------------------
  Page                                Preview
  ----------------------------------- -------------------------------------------------------
  Executive Overview                  ![Executive
                                      Overview](screenshots/01-Executive-Overview.png)

  Sales Performance                   ![Sales
                                      Performance](screenshots/02-Sales-Performance.png)

  Product Analysis                    ![Product
                                      Analysis](screenshots/03-Product-Analysis.png)

  Customer Analysis                   ![Customer
                                      Analysis](screenshots/04-Customer-Analysis.png)

  Store Performance                   ![Store
                                      Performance](screenshots/05-Store-Performance.png)

  Employee Performance                ![Employee
                                      Performance](screenshots/06-Employee-Performance.png)

  Returns Analysis                    ![Returns
                                      Analysis](screenshots/07-Returns-Analysis.png)

  Data Quality                        ![Data Quality](screenshots/08-Data-Quality.png)
  -------------------------------------------------------------------------------------------

## Selected findings

The core sales KPIs use valid sales lines where `Quantity > 0` and
`DiscountRate` is between 0 and 1 inclusive.

  KPI                                Result
  --------------------- -------------------
  Valid sales lines                  19,999
  Distinct invoices                  19,983
  Units sold                         53,972
  Gross sales             KES 61,298,956.45
  Total discounts          KES 2,586,445.06
  Net sales               KES 58,712,511.39
  Cost of goods sold      KES 46,284,869.90
  Gross profit            KES 12,427,641.49
  Gross profit margin                21.17%

Other observations from the synthetic dataset:

-   Personal Care generated the highest category net sales and gross
    profit.
-   Stationery recorded the highest category gross profit margin at
    24.04%.
-   Consumer customers contributed approximately 74.01% of net sales.
-   Kitengela recorded the highest store net sales, while Thika recorded
    the highest store gross profit.
-   Peter Kilonzo had the highest employee-associated net sales and
    gross profit in the analysis.
-   Damaged Item was the most frequent return reason; Late Delivery had
    the largest reason-level refund amount.

These are descriptive findings from the synthetic dataset, not causal
conclusions or claims about a real retailer.

## Data quality and treatment

The profiling and cleaning process identified, among other issues:

-   120 missing `CustomerID` values in Sales. These records were
    retained and represented as Unknown Customer/Unknown Segment where
    appropriate.
-   One zero-quantity sales record (`SL000261`) and one invalid discount
    rate (`SL000521`, value `1.25`). Both were flagged and excluded from
    core sales KPI calculations.
-   One product with a zero selling price (`PRD0016`), flagged for
    investigation and excluded from product-performance analysis.
-   One employee-store mismatch (`EMP009`, `STR099`) that remains
    unresolved pending confirmation.
-   One zero-quantity return (`RET00005`), excluded from valid
    returned-unit and refund measures.
-   Customer contact and text-standardisation issues, which were
    documented and treated where appropriate.

The detailed issue register, treatments, validation checks and
limitations are in
[`documentation/Data-Quality-Report.docx`](documentation/Data-Quality-Report.docx).

## Documentation

-   [Project Findings and Business
    Insights](documentation/Project-Findings.docx)
-   [Data Quality Assessment
    Report](documentation/Data-Quality-Report.docx)

## Repository structure

``` text
KenyaMart-Retail-Analytics/
├── assets/
│   └── MWENDRIX-Logo.png
├── data/
│   ├── KenyaMart_Retail_Dataset.xlsx
│   └── Data_Dictionary.xlsx
├── documentation/
│   ├── Project-Findings.docx
│   └── Data-Quality-Report.docx
├── powerbi/
│   ├── KenyaMart_Retail_Report.pbix
│   └── MWENDRIX_PowerBI_Theme.json
├── screenshots/
│   ├── 01-Executive-Overview.png
│   ├── 02-Sales-Performance.png
│   ├── 03-Product-Analysis.png
│   ├── 04-Customer-Analysis.png
│   ├── 05-Store-Performance.png
│   ├── 06-Employee-Performance.png
│   ├── 07-Returns-Analysis.png
│   └── 08-Data-Quality.png
└── README.md
```

## How to explore the project

1.  Start with the dashboard screenshots in `screenshots/`.
2.  Read the project findings and data-quality report in
    `documentation/`.
3.  Open `powerbi/KenyaMart_Retail_Report.pbix` in Microsoft Power BI
    Desktop to explore the interactive report.
4.  Review the dataset and data dictionary in `data/`.

The Power BI report is designed to be explored interactively. Some
visuals and measures depend on the relationships and model included in
the PBIX file.

## Limitations and responsible interpretation

-   The dataset is synthetic; results are for demonstration and learning
    only.
-   Missing customer identifiers mean some sales cannot be attributed to
    a named customer.
-   The employee-store mismatch and selected invalid values remain
    flagged for investigation rather than being corrected without
    evidence.
-   Store target achievement is unusually low relative to actual sales
    in this synthetic dataset. The target scale and definitions require
    confirmation; the results should not be treated as evidence of
    actual store underperformance.
-   2026 return dates may represent late returns. They were retained
    pending business confirmation.
-   Sales and return measures use documented validity rules; the
    relevant scope should be considered when comparing figures.

## About MWENDRIX Analytics

**MWENDRIX Analytics** is a data analytics portfolio brand focused on
turning business data into clear, practical insights.

**See Beyond the Numbers.**
