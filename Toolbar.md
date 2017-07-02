## Toolbar 



Quick access with Toolbar buttons to 

- 5 [Searches](EaSearches)
- 5 [Services](Services) or [Scripts](Scripts)

![](images/ToolbarWithService.png)

Configure an Action for your Toolbar button:

- [Search](EaSearches) 
- [Service](Services), a predefined action
- [Script](Scripts), your beloved script in your script language 

you want to perform by clicking on a button with your Button-Name and your Helptext.

Then later just press the named Button and hoTools performs the stored Action. The stored Action may use selected EA items like Packages, Diagrams, Model-Elements, Attributes, Search Results, etc. 


### Search

Enter your Button and run the stored Search.

| Type      | &lt;Search Name> | &lt;Seach Term> |  Description                             | 
|-----------|------------------|-----------------|------------------------------------------|
| [EA Search](http://sparxsystems.com/enterprise_architect_user_guide/13.0/model_navigation/search_view.html) | Simple           | my              |  Search with EA Search 'Simple' for 'my' |
| [SQL](Scripts)| myScript.sql | mySearchTerm* | Run the hoTools SQL script file|



### Service / Script 

Press your Button and run the stored [Service](Services) or [Script](Scripts).


| Type      | Name |   Description                             | 
|-----------|------|------------------------------------------|
| [Service](Services) | LockPackage | Run the Service |
| [Script](Scripts)| hoDemo.run | Run the Script|


### Example

- Button 'M1' may run the Search to display my modules
- Button 'TDia' may run the [SQL Search](SQL) TopDiagrams.sql
- Button 'L' may lock the selected Package (see [Services](Services))
- Button 'UL' may unlock the selected Package (see [Services](Services))
- Button 'ULA' may unlock all items locked by current user (see [Services](Services))
- Button 'Upd' may run your Script 'UpdateMyModule.Run' (see [Scripts](Scripts))

### Settings

#### Settings Toolbar

[File, Settings Toolbar](SettingsForToolbarsAndServices)

![](images/SettingsToolbar.png)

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
  - [File, Settings Toolbar](SettingsForToolbarsAndServices)
  - [File, Setting General](SettingsGeneral)








