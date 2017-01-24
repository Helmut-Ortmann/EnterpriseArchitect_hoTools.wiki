## Searches
### Define Searches
You can define Searches by:
- [EA Search](http://sparxsystems.com/enterprise_architect_user_guide/13.0/model_navigation/search_view.html) 
- [SQL Search](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SQL) hoTools SQL development environment

All SQL Searches and the &lt;Search Term> allow to use [wild card](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/WildCards). hoTools automatically transforms the wild card into the one supported by your DB (database).

 
### Run Searches
You can run Searches by Button in [Toolbar](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Toolbar) and [Global Keys](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/GlobalKeys):
- EA Searches
- hoTools [SQL](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SQL) queries (in fact a *.sql file which is in the SQL path (see [Settings SQL](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsSqlAndScript)) )

### Quick Search

With [Quick Search](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/QuickSearch) you can insert your string to search and just press Enter.

### Define Search
For a Search you can define in the context of [Toolbar](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Toolbar) or [Global Keys](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/GlobalKeys):
- Caption of Button to show in [Toolbar](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Toolbar)
- Tooltip to show in [Toolbar](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Toolbar)
- Search
  -  EA Search Name (has to be a valid EA Search)
  -  SQL file name (*.sql) which is in paths (see [Settings SQL](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsSqlAndScript))
- &lt;Search Term> (The text which replaces &lt;Search Term> at run time (as you know from EA)) 
  - e.g. 'My*' for a SQL like a statement
  - Note: hoTools SQL files handles wildcards for you (*,%,..) 

### Toolbar with Search

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/ToolbarSettingSearchExample.png)

### Find a SQL Search

You can define the SQL file by:
- SQL file name with 'mySearch.sql' (set the SQL Path in Settings) 
- SQL file name with path like 'c:\..\..\mySearch.sql'


### Define a global Key

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/SettingsGlobalKeys.png)
