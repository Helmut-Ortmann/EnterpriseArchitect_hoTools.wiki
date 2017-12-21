## Toolbar 

Quick access with hoTools Toolbar buttons to 

- 10 [Searches](EaSearches) (EA, hoTools, [LINQPad](LinqToSql)
- 10 [Services](Services) or [Scripts](Scripts)

![](images/ToolbarWithService.png)


Quickly run different Searches for the &lt;Search Term> 'myFunction'. In [Settings](#settings-toolbar-my-choice) use:

- &lt;Search Term> as Search Term, see [Settings](#settings-toolbar-my-choice)

![](images/ToolbarSearch1.png)

Configure an Action for your Toolbar button:

- [Search](EaSearches) 
- [Service](Services), a predefined action
- [Script](Scripts), your beloved script in your script language 

you want to perform by clicking on a button with your Button-Name and your Helptext.

Then later just press the named Button and hoTools performs the stored Action. The stored Action may use selected EA items like Packages, Diagrams, Model-Elements, Attributes, Search Results, etc. 


### Search

In the field &lt;Search Term> you can enter:

- Fix Search Term to use in Query
- &lt;Search Term> to use the value from GUI

With '&lt;Search Term>' you can quickly run different Searches with the same '&lt;Search Term>'.

Enter your Button and run the stored Search.

| Type      | &lt;Search Name> | &lt;Search Term> |  Description                             | 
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

#### Settings Toolbar my choice

Settings toolbar with:

 - Service
    - GUID Copy GUID to Clipboard 
    - Names  Copy and sort selected names to Clipboard (Diagram, Element, Package,..)
    - Review Out an identification of the selected item (Name, Type, GUID) to Clipboard 
 - Find (fast switch between different Searches)
    - F Search with <Search Term> in GUI
    - Q Search Quick Search 
    - S Search Simple

![](images/SettingsToolbar1.png)

#### Setting General

To define the SQL search path for your SQL Scripts define it by a semicolon seperated list:

[File, Setting General](SettingsGeneral) 

![](images/SettingsGeneral.png)

### References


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
- [Scripts](Services)
- [Services](Services)
- [Settings SQL](SettingsSqlAndScript)
  - [File, Settings Toolbar](SettingsForToolbarsAndServices)
  - [File, Setting General](SettingsGeneral)
- [SQL Search](SQL)
- [Toolbar](Toolbar)
- [Searches](EaSearches)








