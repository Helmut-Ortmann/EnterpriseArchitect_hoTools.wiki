# Export Excel & co

## SQL to Excel

Run your *.sql file and output it to Excel. Just enter the SQL name. You may use [Autocomplete](FindSearch#autocomplete) or [Fuzzy](FindSearch#find-search) to find your SQL Search.

1. Enter SQL name ([Find Search](FindSearch))
2. Run SQL Search
3. Do, Run and export SQL results to Excel

![](images/SqlToExcel.png)

![](images/SqlPath.png)

## Clipboard to Excel

- Run your Query (EA, or hoTools)
  - e.g.: [Quick Search](QuickSearch) 
- EA shows the results in the Model Search Window
- Select all or the needed rows
  -  You may use the EA  
- Copy result to Clipboard (CTRL+A, CTRL+C)
- hoTools: [Do](Do-features), Export csv of Clipboard to Excel (you don't need Excel)

Note: csv has some limitations. Notes, special characters may cause issues. If you experience trouble, do hide the Notes column or use the SQL to Excel functionality.

### Menu Do 
![](images/DoExport.png)

## Results in Excel

![](images/ExportResultsToExcel.png)





## Menu Do

Note that these Menu entries may be dependent on your [General Settings](SettingsGeneral) and you may not see all.



Besides Export from *.csv or hoTools [SQL](Sql) the Menu Do contains some further useful features:

| Name                                 | Description                                 |
|--------------------------------------|---------------------------------------------|
| Export SQL results to Excel          | Exports the SQL results of the current &lt;Search Name&gt; to Excel. No Excel is required. |
| Export CSV of Clipboard to Excel     | Exports the CSV text of Clipboard to an Excel. No Excel is required.|
| Create Activity for Operation        | [Activity from Operation](ActivityFromOperation)    |
| Show Folder (Package if VC, Code) |  [Show Folder](ShowFolder)                                           |
| Change Author                        | Change the author of Selected Package or Element                                           |
| Change Author (recursive)            | Change the author of Selected Package or Element (recursive)                                |

### Menu Do in hoTools

![](images/MenuDo.png)

### Menu Do in SQL and Script
![](images/MenuSqlDo.png)

## Configuration

see: [Setting SQL + Script](SettingsSqlAndScript)

![](images/SettingsSqlAndScript)


## References

- [Menu Do](Do-features)
- [Execute Search](ExecuteSearch)
- [hoTools](hoTools)
- [Find Search](FindSearch)
- [Quick Search](QuickSearch)
- [Settings General](SettingsGeneral)
- [Setting SQL + Script](SettingsSqlAndScript)
- [SQL](Sql)


