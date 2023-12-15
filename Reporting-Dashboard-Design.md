Primary data comes from Excel files:

## There are three Excel files that contribute data to PowerBI
* Data_Investment contains the end of month balance for each investment (account) and the associated monthly cashflows (deposits/withdrawals).
* Data_Benchmark contains the end of month value for each benchmark (ETF) and the associated monthly cashflows (distributions)
* cash-position contains a summary of the cash balances in various accounts (bank, brokerage, etc)

## Finding the Macros
The Data_Investment and Data_Benchmark Excel files also contain a number of Macros that assist with data entry (the Data Entry tab) and also perform calculations for each investment (rates of return). Accessing Excel Macros:
* Open the Data_Investment or Data_Benchmark Excel files
* From the Developer Tab, choose the Macro button to launch the VBA editor.
* Each investment should have its own tab of data, and for each investment, there are five calculations that are done using code in the VBA editor: XIRR for m/m, XIRR for q/q, XIRR for y/y, return (in dollars) for q/q, and return (in dollars) for y/y.

Data is also transformed within PowerBI
- how?

[To add a new investment, follow these instructions](https://github.com/MarkdaleMGMT/ReportingDashboard/wiki/Adding-a-New-Investment)
