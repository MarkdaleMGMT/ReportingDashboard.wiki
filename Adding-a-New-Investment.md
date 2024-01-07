- Open the Data_Investment Excel file located in the appropriate client folder (provide link to wiki for Cloning files/folders for a new client)
- create a new tab in excel (investments)
- label the tab by the investment name
- label first row (A to H columns) with headings that match other investment tabs
- choose "developer" tab, then choose "visual basic"
- data for Canadian stocks is in module 3
- change all references to the names used by the new investment (first line, reference line in "")
- copy and paste all the code from sheet 2 to the new sheet created
- change labels in the new code to match new investment (i.e. cad to intl, and Canadian to International)
- create new button in the data entry tab

## Advanced Editor

`let
    Source = Excel.Workbook(File.Contents("G:\My Drive\Markdale\Marketing\Quarterly Report Templates\Reporting Dashboard\James Personal\DATA_INVESTMENT.xlsm"), null, true),
    #"TD Open CAD_Sheet" = Source{[Item="TD Open CAD",Kind="Sheet"]}[Data],
    #"Promoted Headers" = Table.PromoteHeaders(#"TD Open CAD_Sheet", [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Date", type date}, {"Value", type number}, {"Cashflow", Int64.Type}, {"Q/Q XIRR", type any}, {"Y/Y XIRR", type any}, {"M/M XIRR", type any}, {"Q/Q Return", type any}, {"Y/Y Return", type any}}),
#"Removed Blank Rows" = Table.SelectRows(#"Changed Type", each not List.IsEmpty(List.RemoveMatchingItems(Record.FieldValues(_), {"", null}))),
    AddSourceColumn = Table.AddColumn(#"Removed Blank Rows", "Source", each "TD Open CAD"),
    #"Renamed Columns" = Table.RenameColumns(AddSourceColumn,{{"Source", "Source"}, {"Value", "CAD Value"}}),
    #"Changed Type1" = Table.TransformColumnTypes(#"Renamed Columns",{{"M/M XIRR", type number}}),
    #"Replaced Value" = Table.ReplaceValue(#"Changed Type1",null,0,Replacer.ReplaceValue,{"Q/Q XIRR", "Y/Y XIRR", "M/M XIRR", "Q/Q Return", "Y/Y Return"})
in
    #"Replaced Value"`