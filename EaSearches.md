## Searches

In most projects, there are a lot of Searches - partly deep hidden in EA menus.

[Find searches](FindSearch) and execute it from hoTools with minimum effort and at one location:

![](images/ToolbarSearch1.png)


- [Toolbar](#run-searches-example), (e.g.F1, Q, S)
- Enter Search Name, [Autocomplete](Autocomplete)
- Enter Search Name, [Fuzzy find Search](FindSearch#find-search)
- Enter Search Term and press 'Enter'
- Double Click in Search Term to enter Clipboard Content and run the Search 
- Export Result to [Excel](Export), [csv](Export)
- [Standard Searches](StandardSearches) 

### Inventory

hoTools inventories Searches to easily find them at one place. The sources are:

- EA Searches defined by hoTools in 'EAStandardSearches.json' (installation folder)
- MDGs
- Personal Searches of EA (my)
- [SQL](SQL) searches defined by [SQL path](SettingsGerneral)
- LINQPad searches defined by [LINQPad path](SettingsGerneral)
- [Standard Searches](StandardSearches) 



### Define Searches

You can define Searches by:

- [EA Search](http://sparxsystems.com/enterprise_architect_user_guide/13.0/model_navigation/search_view.html) 
- [LINQPad](LinqToSql)
- [SQL Search](SQL) hoTools SQL development environment
- [Standard Searches](StandardSearches) 

All SQL Searches and the &lt;Search Term> allow using [wild card](WildCards). hoTools automatically transforms the wild card into the one supported by your DB (database).

 
### Run Searches
You can run Searches by Button in [Toolbar](Toolbar) and [Global Keys](GlobalKeys):

- EA Searches
- hoTools [SQL](SQL) queries (in fact a *.sql file which is in the SQL path (see [Settings SQL](SettingsSqlAndScript)) )

### Run Searches Example

![](images/ToolbarSearch1.png)


-  One Click on F, Q, or S runs the Search with the Search Term 'myFunction'
-  Enter in Quick Search runs the Search 'Quick Search'
-  Enter in myFunction runs the Search 'Quick Search'
-  Left Double Click in myFunction inserts the Clipboard and runs the Search 'Quick Search'

### Quick Search

With [Quick Search](QuickSearch) you can insert your string to search and press Enter.

### Define Search
For a Search you can define in the context of [Toolbar](Toolbar) or [Global Keys](GlobalKeys):

- The caption of Button to show in [Toolbar](Toolbar)
- Tooltip to show in [Toolbar](Toolbar)
- Search
  -  EA Search Name (has to be a valid EA Search)
  -  SQL file name (*.sql) which is in paths (see [Settings SQL](SettingsSqlAndScript))
- &lt;Search Term> (The text which replaces &lt;Search Term> at run time (as you know from EA)) 
  - e.g. 'My*' for a SQL like a statement
  - Note: hoTools SQL files handles wildcards for you (*,%,..) 

### Toolbar with Search

![](images/ToolbarSettingSearchExample.png)

### Find a SQL Search

You can define the SQL file by:

- SQL file name with 'mySearch.sql' (set the SQL Path in Settings) 
- SQL file name with path like 'c:\..\..\mySearch.sql'


### Define a global Key

![](images/SettingsGlobalKeys.png)

# References

- [Autocomplete find Search](Autocomplete)
- [Edit SQL Search](SqlExternalEdit)
- [Execute Search](ExecuteSearch)
- [Export SQL results to Excel](Export)
- [Export csv from Clipboard to Excel](Export)
- [Find Search](FindSearch)
- [Fuzzy find Search](FindSearch#find-search)
- [LinqPad](LinqToSql)
- [MdgBasic: Basic Searches and more](MdgBasic)
- [MdgCompilation: Advanced Searches and more](MdgCompilation)
- [Quick Search](QuickSearch)
- [Settings SQL](SettingsSqlAndScript)
- [SQL Search](SQL)
- [Standard Searches](StandardSearches)
- [Toolbar](Toolbar)
