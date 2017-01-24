## Toolbar 

Quick access with Toolbar buttons to 

- 5 [Searches](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/EaSearches)
- 5 [Services](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services) or [Scripts](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Scripts)

Configure an Action for your Toolbar button:

- [Search](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/EaSearches) 
- [Service](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services), a predefined action
- [Script](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Scripts), your beloved script in your script language 

you want to perform by clicking on a button with your Button-Name and your Helptext.

Then later just press the named Button and hoTools performs the stored Action. The stored Action may use selected EA items like Packages, Diagrams, Model-Elements, Attributes, Search Results, etc. 


### Search

Enter your Key Combination like'CTRL+F1' and run the stored Search.

| Type      | &lt;Search Name> | &lt;Seach Term> |  Description                             | 
|-----------|------------------|-----------------|------------------------------------------|
| [EA Search](http://sparxsystems.com/enterprise_architect_user_guide/13.0/model_navigation/search_view.html) | Simple           | my              |  Search with EA Search 'Simple' for 'my' |
| [SQL](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Scripts)| myScript.sql | mySearchTerm* | Run the hoTools SQL script file|



### Service / Script 

Enter your Key Combination like 'CTRL+F1' and run the stored [Service](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services) or [Script](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Scripts).


| Type      | Name |   Description                             | 
|-----------|------|------------------------------------------|
| [Service](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services) | LockPackage | Run the Service |
| [Script](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Scripts)| hoDemo.run | Run the Script|

### Example EA Searches

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/ExampleEASearches.png)


You can configure:
- Caption of Button
- EA Search Name
- <Search Term> which is passed to the Search
- Tooltip


### Example Service

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/ToolbarWithService.png)


You can configure:
- Caption of Button
- [Services](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services)

The [Services](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services) contains:
- Service Name
- Description=Tooltip
- Service Name

### Example

- Button 'M1' may run the Search to display my modules
- Button 'TDia' may run the SQL Query TopDiagrams.sql
- Button 'L' may lock the selected Package (see [Services](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services))
- Button 'UL' may unlock the selected Package (see [Services](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services))
- Button 'ULA' may unlock all items locked by current user (see [Services](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services))
- Button 'Upd' may run your Script 'UpdateMyModule.Run' (see [Scripts](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Scripts))

### Settings

#### Settings Toolbar

[File, Settings Toolbar](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsForToolbarsAndServices)

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/SettingsToolbar.png)

#### Setting General

To define the SQL search path for your SQL Scripts define it by a semicolon seperated list:

[File, Setting General](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsGeneral) 

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/SettingsGeneral.png)

### References

- [Searches](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/EaSearches)
- [Services](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services)
- [Scripts](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services)
- Settings
  - [File, Settings Toolbar](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsForToolbarsAndServices)
  - [File, Setting General](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsGeneral)








