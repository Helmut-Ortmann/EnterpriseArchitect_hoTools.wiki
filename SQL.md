## SQL

Run an SQL script file from EA like

- 'myScript.sql
- 'c:\mySearches\myScript.sql'

Even update or insert is possible. SQL search per file together with all the other [Search](EaSearches) possibilities from one location with [Autocomplete](FindSearch#autocomplete) and [Fuzzy](FindSearch#find-search) search for your search.

    //
    // Show Diagram Items and their Object
    //
    select o.ea_guid AS CLASSGUID, o.object_type AS CLASSTYPE,o.Name AS Name,o.object_type As Type,
    do.diagram_id, do.object_id, objectStyle
    from t_diagramobjects do inner join t_object o on do.object_id = o.object_id
    where do.diagram_id = #Diagram_ID#

There are a lot of [macros](EaSqlMacros) to link to EA at your conveniences like:

- &lt;Search Term&gt;
- &#35;Branch&#35;
- &#35;CurrentItemID&#35;
- &#35;ConnectorID&#35;
- etc.

Note: hoTools also supports [LINQPad (not part of hoTools)](LinqPad) and [LINQ to SQL](LinqToSql).

### Find Search

Find and run arbitrary [Search](EaSearch).

![Find Search](images/ToolbarSearch1.png)

### SQL Editor

Own SQL Editor to support advanced features like macros and templates.

![SQL Editor](http://i.imgur.com/X5k9J44.png)

hoTools SQL has the Search features I have missed in daily project work. There are  [Macros](EaSqlMacros) I missed in EA, [Templates](EaSqlTemplates) to start from, [tabbed editing](#tab-editing) to quickly switch between SQLs and of course all the benefits of using files and using my beloved [SQL Editor](SqlExternalEdit).

It's integrated in [hoTools](hoTools) so you can:

- Execute SQL from freely definable [Global Keys](Settings-Global-Keys)
- Execute SQL from [Toolbar](Toolbar)
- Execute SQL by [Quick Search](QuickSearch)
- Find SQL by [Auto Complete](FindSearch#autocomplete), [Fuzzy Find](FindSearch#find-search) or just typing the SQL name
- [Get SQL error](SqlError)

Part of [installation](Installation) is a sql.zip file with a lot of example scripts. You can start with these or with elaborate [SQL Templates](EaSqlTemplates).
To quickly access EA Items you can choose from a wide range of [SQL Macros](EaSqlMacros). hoTools stores all SQL scripts as files.

Run SQL and output results in EA Model Search Window with [Macros](EaSqlMacros) and &lt;Search Term>:

- Query
- Insert
- Update
- Delete
- [Export SQL results to Excel](Export)
- [Export Clipboard csv to Excel](Export)

### Alternatives

If you like to combine the SQL like query language with the flexibility of a compiled .NET languange like C#, VB, F# you should concider:

- [LINQPad, Interactive develop, test and run LINQ to SQL](LINQPad), the powerful alternative to SQL (write once use everywhere)
- [LINQ to SQL](LinqToSql), write your [Add-Ins](Addin) with LINQ to SQL

## Features

- SQL on file system, you may also use your beloved [SQL Editor](SqlExternalEdit) (*.sql files)
- [Tab Editor](#tab-editing) / [Edit SQL with External Editor](SqlExternalEdit)
- [SQL Macros](EaSqlMacros) (the well known + a lot more)
- [SQL Templates](EaSqlTemplates) (give it a try)
- &lt;Search Term> (as you know it from EA)
- Undo/Redo
- [Toolbar](SettingsForToolbarsAndServices)
- [Global Keys](Settings-Global-Keys)
- Recent files
- [Comments](#comments)
- DB specific as you know from EA
- [Wild cards](WildCards) transformation to current used database ('*','%','_','?','#WC#')
- [Export csv in Clipboard to Excel](Export)
- [Export to Excel](Export)
- Keys
  - CTRL+L Load from file
  - CTRL+R [Run](#run-sql-query)
  - CTRL+S Store
  - CTRL+SHIFT+S  Store all
- [Help, SQL Error](SqlError)
  - Show last error
  - Show SQL as send to EA
- You may edit it outside EA with your favorite Editor (change monitoring)

## Tab Editing

Tabbed Editor. You may also use this as a separated EA Window (see [SQL Settings](SettingsSqlAndScript))

![tab Editing](http://i.imgur.com/X5k9J44.png)

## Run SQL Query

Enter your &lt;Search Term&gt;, here 'XX', and

- Use &lt;Search Term&gt; in your query like 'name = &lt;Search Term&gt;'
- Run by
  - Click on Run Icon
  - 'Enter' in Text Field
  - CTRL+R (Run)
- The results you show in the EA Model Search Window  

![Run SQL Query](http://i.imgur.com/wHKZ961.png)

## Comment

```sql
// ---------------------------------------------
// This is my most worthy Query
// ---------------------------------------------
```

## ToolTips guide you

Almost every input field has a detailed Tooltip. Just hover the Mouse over the field of entry.
For most tasks, you don't need any Documentation or [WiKi](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki).

![Tool Tips](images/SqlToolTipAdvanced.png)

## Settings

see also: [Settings SQL](SettingsSqlAndScript)

![Settings](images/SettingsQueryAndScript.png)

## References

- [Edit SQL with External Editor](SqlExternalEdit)
- [Execute Search](ExecuteSearch)
- [Export SQL results to Excel](Export)
- [Export csv from Clipboard to Excel](Export)
- [Find Search](FindSearch)
- [Global Keys](Settings-Global-Keys)
- [hoTools](hoTools)
- [LINQPad (not part of hoTools)](LinqPad)
- [LINQ to SQL)](LinqToSql)
- [Macros to link to EA](EaSqlMacros)
- [Metrics](Metric)
- [Settings SQL](SettingsSqlAndScript)
- [SQL Macros](EaSqlMacros)
- [SQL](SQL)
- [SQL Error](SqlError)
- [Toolbar](SettingsForToolbarsAndServices)
- Advanced
  - [LINQPad, Interactive test your Code Snippet, LINQ to SQL](LINQPad), the powerful alternative to SQL (write once use everywhere)
  - [LINQ to SQL](LinqToSql), the powerful alternative to SQL for your [Add-In](AddIn) (write once use everywhere)
  - [AddInSimple the show case to develop yout Add-In](AddinSimple)
  - [Hybrid Scripting](HybridScripting)