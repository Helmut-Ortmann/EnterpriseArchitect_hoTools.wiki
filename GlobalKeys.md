## Global Keys

Configure an Action:

- [Search](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/EaSearches) 
- [Service](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services), a predefined action
- [Script](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Scripts), your beloved script in your script language 

you want to perform on a free key combination like'CTRL+F1'.

Then later just press the Key combination like 'CTRL+F1' and hoTools performs the stored Action. The stored Action may use selected EA items like Packages, Diagrams, Model-Elements, Attributes, Search Results, etc. 

### Search

Enter your Key Combination like'CTRL+F1' and run the stored Search.

| Type      | &lt;Search Name> | &lt;Seach Term> |  Description                             | 
|-----------|------------------|-----------------|------------------------------------------|
| [EA Search](http://sparxsystems.com/enterprise_architect_user_guide/13.0/model_navigation/search_view.html) | Simple           | my              |  Search with EA Search 'Simple' for 'my' |
| [SQL](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Scripts)| myScript.sql | mySearchTerm* | Run the hoTools SQL script file|



### Sercice / Script 

Enter your Key Combination like'CTRL+F1' and run the stored [Service](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services) or [Script](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Scripts).


| Type      | Name |   Description                             | 
|-----------|------|------------------------------------------|
| [Service](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services) | LockPackage | Run the Service |
| [Script](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Scripts)| hoDemo.run | Run the Script|



- EA Search
- Name or path of file with a [hoTools SQL]
Run your [Searches](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/EaSearches) or a predefined hoTools [Services](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services) with just a key combination (e.g.: 'CTRL+F1') from everywhere in EA at any time.  

With [Configuration Global Keys](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Settings-Global-Keys) you can define Global Keys to run

- Searches
  - EA [Searches](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/EaSearches)
  - [SQL](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SQL) Searches 
    (in fact an SQL file (*.sql) in the paths defined in [SQL + Script settings](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsSqlAndScript) settings)
- hoTools [Services](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services)

with a global key combination.
### Example

- 'F1+Shift+Ctrl' may run the Search to display my modules
- 'F2+Shift+Ctrl' may run the SQL Query TopDiagrams.sql
- 'F1+Ctrl' may lock the selected Package (see [Services](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services))
- 'F2+Ctrl' may unlock the selected Package (see [Services](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services))
- 'F3+Ctrl' may unlock all items locked by current user (see [Services](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services)
- 'F4+Ctrl' may run your Script 'UpdateMyModule.Run' (see [Scripts](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Scripts)

### Settings
#### Settings Global Keys

Configuration Keys and the  keys are available in EA.

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/SettingsGlobalKeys.png)

#### Setting General

To define the SQL search path for your SQL Scripts define it by a semicolon seperated list:

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/SettingsGGenerals.png)

### References

- [Searches](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/EaSearches)
- [Services](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services)
- [Scripts](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services)




