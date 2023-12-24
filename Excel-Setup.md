The Reporting Dashboard uses at least three excel files to connect data to PowerBI. Before an investment can be added to the Reporting Dashboard, an administrator will need to update various Excel files. The instructions to do this are provided in this post.

- Open the Excel file that contains the data for investments. You should see a file that contains a number of tabs including one tab for data entry, and then a tab for each investment (account).

1. Enable VBA and Macro

 - Developer:
  On the File tab, go to Options > Customize Ribbon. Under Customize the Ribbon and under Main Tabs, select the Developer check box.
 - Enable Macro:
  https://www.ablebits.com/office-addins-blog/enable-disable-macros-excel/#:~:text=Click%20the%20File%20tab%2C%20and%20then%20click%20Options%20at%20the,all%20macros%20and%20click%20OK


2. Data Cleaning


• Select column A, select "Date" to ensure all in the same date format, Column B and C are in "Number" format

![image](https://github.com/MarkdaleMGMT/ReportingDashboard/assets/100668028/ef19808c-fdda-4466-af61-09dedca0e60f)

 
• DO NOT MAKE IT IN TABLE FORAMT 
I already change it to non-table format, if new investment entered, make sure it's not a table, otherwise might cause error in later vba calculations 

• Replace all null with 0 
Home -> Find&Select -> Replace 

![image](https://github.com/MarkdaleMGMT/ReportingDashboard/assets/100668028/b40f4254-2d31-4936-93f9-282a4aa23256)


