Our family office provides clients with periodic consolidated reports of their financial position
(quarterly). We are improving our reporting process by giving clients better access to a representation of
their financial data using PowerBI.

**Goals:**
1. Use PowerBI to create portfolio dashboards for each client (via web link)
2. Replicate current quarterly report using PowerBI Online (create PDF)
3. Streamline the report generation process. Increase the accuracy and integrity of data (by
minimizing manual data entry and formatting).

**Current Data Sources:**

* Xero, Quickbooks (csv, pdf, api) - Accounting records, including income statements and balance
* sheets
* Bank and brokerage statements (csv, pdf)
* Statements from private equity funds (pdf)
* Stock price data from Google, Yahoo Finance (csv, pdf, api)
* Other records. Ex. Real estate benchmarks (csv, pdf)
* Multiple owners of the data

**Where to Store Data?**
* Excel?
* Sheets?
* SQL?
* Store in Google Drive (Folders)?
* Transform data using Power Query Editor:
* In Excel or PowerBI (transform data using Power Query Editor)?
* Download and read PDFs suing Power Query Editor?
* Transform data to ensure no duplicates, common formatting, etc

**Elements (tables, charts, text)**

Here is a list of the components of our quarterly report, we want to re-create each of these components
to display using PowerBI. Ideally, we would like to be able to associate each table & chart with text
description.

1. Mission/Philosophy
> * STATIC TEXT: This text will be standard from a template
2. Investment Objectives
> * STATIC TEXT: This text will be standard from a template
> * INSERT TEXT: List investment objectives
3. Portfolio Benchmarks
> * TABLE: Show breakdown of each asset class, benchmark, and benchmark percentage.
> (Columns: Asset Class, Benchmark, Percentage. Rows: Table headings, each benchmark
> listed)
> * INSERT TEXT: Further elaboration on portfolio benchmarks
4. Economic Update
> * INSERT TEXT: Further elaboration on latest economic updates
5. Portfolio Update
> * INSERT TEXT: Further elaboration on portfolio performance
6. Performance Dollar Returns
> * TABLE: Lists all investments or asset classes by dollar value returns. By quarter and by
> year. (Columns: Investment, Q/Q Return $, Benchmark, Y/Y Return $, Benchmark. Rows:
> Table headings, Investment type)
> * INSERT TEXT: Provide further elaboration on portfolio performance by $
7. Performance Percentage Returns
> * TABLE: Lists all investments or asset classes by percentage returns. By quarter and by
> year. (Columns: Investment, Q/Q Return %, Benchmark, Y/Y Return %, Benchmark.
> Rows: Table headings, Investment type)
> * INSERT TEXT: Provide further elaboration on portfolio performance by %
8. Asset allocation
> * TABLE: List all asset allocations. (Columns: Asset Class, Value, Allocation. Rows: Table
> headings, Asset Class Type)
> * INSERT TEXT: Provide further elaboration on asset allocation table
> * PIE CHART: (x: asset class type)
> * INSERT TEXT: Provide further elaboration on asset allocation pie chart
> * BAR GRAPH: (x: date, y: percentage)
> * INSERT TEXT: Provide further elaboration on asset allocation bar graph
9. Performance
> * STACKED MOUNTAIN CHART: Total portfolio performance. (x: dates, y: values)
> * INSERT TEXT: Provide further elaboration on stacked mountain performance chart
10. Portfolio vs Benchmark
> * LINE GRAPH: (x: date, y: values)
> * INSERT TEXT: Provide further elaboration on Portfolio vs. Benchmark line graph
11. Commitments:
> * TABLE: Private equity commitments and their value. (Columns: Name, Currency,
> Commitment, Funded, Un-funded, Starting date, Term, Rows: Table headings,
> Commitment Types) Include summary total at the bottom.
> * INSERT TEXT: Provide further elaboration on commitment table
12. Cash Position:
> * TABLE: Breakdown of cash allocation. (Columns: Name, CAD $, USD $. Rows: Table
> headings, Cash type in Dollars. Include summary total at the bottom, combined CAD $, and
> exchange rate)
> * INSERT TEXT: Provide further elaboration on cash position table
13. Cashflow:
> * BAR CHART: Income vs. Expenses (x: date, y: values)
> * INSERT TEXT: Provide further elaboration on cash flow bar chart
14. Recommendations
> * INSERT TEXT: Provide recommendations on investment strategies
> 15. Contact Information
> * INSERT TEXT: Footer with address, name, & contact information