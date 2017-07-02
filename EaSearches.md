## Searches
### Define Searches
You can define Searches by:
- [EA Search](http://sparxsystems.com/enterprise_architect_user_guide/13.0/model_navigation/search_view.html) 
- [SQL Search](SQL) hoTools SQL development environment

All SQL Searches and the &lt;Search Term> allow to use [wild card](WildCards). hoTools automatically transforms the wild card into the one supported by your DB (database).

 
### Run Searches
You can run Searches by Button in [Toolbar](Toolbar) and [Global Keys](GlobalKeys):
- EA Searches
- hoTools [SQL](SQL) queries (in fact a *.sql file which is in the SQL path (see [Settings SQL](SettingsSqlAndScript)) )

### Quick Search

With [Quick Search](QuickSearch) you can insert your string to search and just press Enter.

### Define Search
For a Search you can define in the context of [Toolbar](Toolbar) or [Global Keys](GlobalKeys):
- Caption of Button to show in [Toolbar](Toolbar)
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
