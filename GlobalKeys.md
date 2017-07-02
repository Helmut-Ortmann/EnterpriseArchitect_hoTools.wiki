## Global Keys

Configure an Action:

- [Search](EaSearches) 
- [Service](Services), a predefined action
- [Script](Scripts), your beloved script in your script language 

you want to perform on a free key combination like'CTRL+F1'.

Then later just press the Key combination like 'CTRL+F1' and hoTools performs the stored Action. The stored Action may use selected EA items like Packages, Diagrams, Model-Elements, Attributes, Search Results, etc. 

### Search

Enter your Key Combination like'CTRL+F1' and run the stored Search.

| Type      | &lt;Search Name> | &lt;Seach Term> |  Description                             | 
|-----------|------------------|-----------------|------------------------------------------|
| [EA Search](http://sparxsystems.com/enterprise_architect_user_guide/13.0/model_navigation/search_view.html) | Simple           | my              |  Search with EA Search 'Simple' for 'my' |
| [SQL](Scripts)| myScript.sql | mySearchTerm* | Run the hoTools SQL script file|



### Service / Script 

Enter your Key Combination like 'CTRL+F1' and run the stored [Service](Services) or [Script](Scripts).


| Type      | Name |   Description                             | 
|-----------|------|------------------------------------------|
| [Service](Services) | LockPackage | Run the Service |
| [Script](Scripts)| hoDemo.run | Run the Script|



### Example

- 'F1+Shift+Ctrl' may run the Search to display my modules
- 'F2+Shift+Ctrl' may run the SQL Query TopDiagrams.sql
- 'F3+Ctrl' may lock the selected Package (see [Services](Services))
- 'F4+Ctrl' may unlock the selected Package (see [Services](Services))
- 'F5+Ctrl' may unlock all items locked by current user (see [Services](Services))
- 'F6+Ctrl' may run your Script 'UpdateMyModule.Run' (see [Scripts](Scripts))

### Settings

#### Settings Global Keys

[File, Settings Global Keys](Settings-Global-Keys)

![](images/SettingsGlobalKeys.png)

#### Setting General

To define the SQL search path for your SQL Scripts define it by a semicolon seperated list:

[File, Setting General](SettingsGeneral) 

![](images/SettingsGeneral.png)

### References

- [Searches](EaSearches)
- [Services](Services)
- [Scripts](Services)
- [Export csv of Clipboard to Excel](Export)
- [Export result of hoTools SQL](Export)
- Settings
  - [File, Settings Global Keys](Settings-Global-Keys)
  - [File, Setting General](SettingsGeneral)




