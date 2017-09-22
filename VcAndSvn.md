## Version Control (VC + SVN)

Version Control + SVN features:

- VC general
  - Change xml file for a VC (Version Controlled) package
  - Check-In as [Service](services)
  - Check-Out as [Service](services)
  - Show Folder VC Package
  - Get VC latest (recursive)
- SVN
  - Show Tortoise Log
  - Show Tortoise Repo Browser
  - Set SVN Keywords (useful for EA Documentation, Version information, Author, ..) 
  - etc.

![](images/VcAndSvnSupport.png)

### Set / Change *.xml file

Often it's annoying to change an *.xml file. The result is: The *.xml file structure doesn't reflect the EA package structure.

**Procedure: to change .xml file**

Set/Change the *.xml file path for a VC (Version Controlled) package

1. Check-In the package for which you want to change the *.xml file
2. Move the *.xml file to the new location and check it in
3. Click on Set/Change VC *.xml file
4. Enter new *.xml file path

### Services

![](images/VcServices.png)

hoTools provides [Services](Services) of the often used functions. You can put your needed [services](Services) by [configuration](SettingsForToolbarsAndServices) on 

- [Key](Settings-Global-Keys)
- [Button](SettingsForToolbarsAndServices)

to activate the function with just one Click.


#### Check-In

Mark a package and click on Button or your defined global Key.

#### Check-Out

Mark a package and click on Button or your defined global Key.

### VC + SVN Support**

Enable the VC and or SVN - Support with [General Settings](SettingsGeneral).

![](images/SettingsGeneralVc.png)



## References

- [Configuration General](SettingsGeneral)
- [Configuration Keys](Settings-Global-Keys)
- [Configuration Buttons](SettingsForToolbarsAndServices)
- [Services](Services)
