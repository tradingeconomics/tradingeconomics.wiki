You the Trading economics API to import data directly into your Excel spreadsheet. 

To start please download a sample worksheet from 

http://api.tradingeconomics.com/files/TE_API.xls


Functions:

Latest Value

Returns the latest value for the country-indicator passed as parameter.

    =TEGetValue(?CLIENT_KEY:CLIENT_SECRET?, ?country?, ?indicator?)
Results Table

Builds a table with requested data from the cell below.

    =TEGetTable(?CLIENT_KEY:CLIENT_SECRET?, ?query type?, ?countries?, ?indicators?)
This function accepts additional parameter to specify which fields you want to be shown.
    =TEGetTable(?CLIENT_KEY:CLIENT_SECRET?, ?query type?, ?countries?, ?indicators?, ?[ColumnName1, ColumnName2....]?)
Query type
Query type can be one of the following: country, matrix, historical, markets, calendar, forecast

Example:
    =TEGetTable(?CLIENT_KEY:CLIENT_SECRET?, ?calendar?, ?united states?, ?gdp?)
Macros:

In order to use macros, you have to set the credentials (user key/secret) on "Config" Sheet.

TE_BTN_GET_DATA()
Gets executed on "Get Data" button click.


Important: Do not forget to press yes in excel security questions to enabling VB and macros.