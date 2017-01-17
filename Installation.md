## Installation 

### Requirements
- Windows
- .NET 4.5 or greater
- EA 10.0 or greater (some functions are not supported with EA 9.0, possible Exception)
- Local administration rights for installation

### Install
- Uninstall a previous release
- Click on hoTools.msi and follow the instructions

#### SPARX EA
- [SPARX: Import MDG Technology to Model](http://sparxsystems.com/enterprise_architect_user_guide/13.0/modeling_tools/importmdgtechnologies.html)
- [SPARX: Manage MDG Window](http://www.sparxsystems.com/enterprise_architect_user_guide/13.0/modeling_tools/manage_mdg_technologies.html)
- [SPARX: Manage Add-Ins](http://www.sparxsystems.com/enterprise_architect_user_guide/13.0/automation/addinmanager.html
)

#### hoModelViewsMDG.xml

[Features](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/hoModelViewMDG)

In users\<userName>AppData\Local\Apps\hoTools\ you find the MDG 'hoModelViewsMDG.xml'. To install it see:

- [Import MDG Technology to Model](http://sparxsystems.com/enterprise_architect_user_guide/13.0/modeling_tools/importmdgtechnologies.html)


It contains Model Views and Searches for:

- Diagrams
- Diagram Types

### Settings
- EA
  - In EA: Extension, Addin Windows is selected
  - In EA: Manage Addins, MDG: hoTools is selected
  - hoToolsRemove.ps1 (deinstall with PowerShell, just for convenience)
- hoTools Settings
  - hoTools Tab 
    * [General](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsGeneral)
    * [LineStyle](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Setting-default-Linestyle)
    * [Toolbar](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Settings-for-Toolbars-and-Services)
    * [Keys](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Settings-Global-Keys) 
  - SQL and Script Tab
   * [SQL + Script ](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Settings-for-Toolbars-and-Services) 

  hoTools saves the settings.

### Folders involved
It may slightly differ dependent on the Windows release.

#### Application / Software
users\<userName>AppData\Local\Apps\hoTools\

| Name                    | Description                                               |
|-------------------------|-----------------------------------------------------------|
| ActiveX.dll.config      | Default configuration                                     |
| EaStandardSearches.json | Documentation EA Standard Searches for Searching          |
| [hoModelViewsMDG.xml](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/hoModelViewMDG)     | MDG: Model Views (Diagram, Example to structure Searches  |
| [hoToolsBasic.xml](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/MdgBasic)        | MDG: Basic Searches for hoTools                           |
| [hoToolsCompilation.xml](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/MdgCompilation)  | MDG: Compilation of Searches for hoTools                  |
| SQL.zip                 | Some of my searches you may use to see how it works       |


#### Configuration

users\<userName>AppData\Roaming\Apps\ho\hoTools\..

| Name              | Description                                                                             |
|-------------------|-----------------------------------------------------------------------------------------|
| user.config       | Current configuration, delete to get the default settings                               |
| UserSearches.json | Definition of user Searches to easily [find](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/FindSearch) them, just an easier [access](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/FindSearch) to your Searches |



#### SQL error
The files are also accessable via hoTools, Help menu.
  
* %APPDATA%\Sparx Systems\EA\dberror.txt (Last SQL error, deleted before SQL is processed)
* %APPDATA%\Sparx Systems\EA\hoTools_LastSql.txt (The SQL string send to database)
* %APPDATA%\Sparx Systems\EA\hoTools_SqlTemplatesAndMacros.txt (hoTools Macros and templates, after first SQL execution)


### References
- [Manage Add-Ins](http://www.sparxsystems.com/enterprise_architect_user_guide/13.0/automation/addinmanager.html)

- MDG
  - [SPARX: Import MDG Technology to Model](http://sparxsystems.com/enterprise_architect_user_guide/13.0/modeling_tools/importmdgtechnologies.html)
  - [SPARX: Manage MDG Technologies](http://sparxsystems.com/enterprise_architect_user_guide/13.0/modeling_tools/manage_mdg_technologies.html)
