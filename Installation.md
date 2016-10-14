## Installation 

hoTools is shipped with:


- hoTools.msi file
- sql.zip Example sql files 

### Requirements
- Windows
- .NET 4.5 or greater
- EA 9.0 or greater
- Local administration rights for installation

### Install
- Uninstall a previous release
- Click on hoTools.msi and follow the instructions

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

  The settings are saved.

### Folders involved
It may slightly differ dependent of the Windows release.

#### Application / Software
users\<userName>AppData\Local\Apps\hoTools\

| Name | Description |
|------|-------------|
| ActiveX.dll.config| Default configuration |
| EaStandardSearches.json | Documentation EA Standard Searches for Searching |
| SQL.zip | Some of my searches you may use to see how it works |


#### Configuration
Delete to get default configuration.
* users\<userName>AppData\Roaming\Apps\ho\hoTools\user.config

#### SQL error
The files are also accessable via hoTools, Help menu.
  
* %APPDATA%\Sparx Systems\EA\dberror.txt (Last SQL error, deleted before SQL is processed)
* %APPDATA%\Sparx Systems\EA\hoTools_LastSql.txt (The SQL string send to database)
* %APPDATA%\Sparx Systems\EA\hoTools_SqlTemplatesAndMacros.txt (hoTools Macros and templates, after first SQL execution)
