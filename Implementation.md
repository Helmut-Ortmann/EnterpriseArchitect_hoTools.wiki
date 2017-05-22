## Implementation

Here you find information related to understanding and enhance the implementation.

### IDE: Vissual Studio 2017 Community

Start VS2017 as Administrator to ensure installation of COM *.dlls!

### Structure

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/DependenciesGraph.png)

| Projects | Description | Addin Tab |
|--------|-------------|-----------|
|hoToolsGui | MainWindow |'hoTools'|
|hoToolsRoot| Basic class to register hoTools Addin by EA| |
|AddinFramework| Geert Bellekens Framework, modified||
|DuoVia.FuzzyStrings| Fuzzy Search algorithm from Duovia Inc.||
|EaServices| Reusable services ||
|hoFindAndReplace| Find and Replace| 'Find'|
|[HybridScriptDll](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/HybridScripting) | Example how to develop an C# .dll to call from EA Script (VB,JavaScript, JScript)| no |
|[HybridScriptExe](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/HybridScripting) | Example how to develop an C# .exe to call from EA Script (VB,JavaScript, JScript)| no |
|hoSqlGui| SQL + Script | 'SQL' and 'Script'|
|Setup| WIX project to create a Windows installer *.msi||
|Util| Utilities||   

### Needed

I use NuGet packages. To build the *.msi with WIX Setup Project I use paths to the dlls. I haven't found a better way.

| Name                      | Package                   | Description                          | *.dll             |
|---------------------------|---------------------------|--------------------------------------|-------------------|
| ClosedXML                 | ClosedXML.0.81            | XML access for Excel                 | ClosedXML.dll     |
| DocumentFormat.OpenXml    | DocumentFormat.OpenXml.2.5| XML library                          | DocumentFormat.OpenXml.dll|
| Interop.EA.dll            | no                        | EA DLL to connect .NET to COM (SPARX). Use from your EA Installation (not delivered!)|Interop.EA.dll  |         
| Json.NET                  | Newtonsoft.Json.10        | JSON framework for .NET              |Newtonsoft.Json.dll|
| KBCsv                     | KBCsv.5.0.0               | CSV import                           |KBCsv.dll       |
| KBCsv.Extension.Data      | KBCsv.Extension.Data.5.0.0| CSV import Extensions                |KBCsv.Extensions.Data.dll       |
| WIX TOOLSET               | no                        | To create Windows installer package  |no       |


### Folders involved

It may slightly differ dependent on the Windows release.

#### Application / Software

The deployed application with defauklt settings.

users\<userName>AppData\Local\Apps\hoTools\

| Name | Description |
|------|-------------|
| hoToolsGui.dll.config| Default configuration |
| EaStandardSearches.json | Documentation EA Standard Searches for Searching |
| Settings.json | Diagram and Diagram Object Styles |
| SQL.zip | Some of my searches you may use to see how it works |

#### Configuration

Delete to get default configuration.

users\<userName>AppData\Roaming\Apps\ho\hoTools\user.config

| Name             | Description                      |
|------------------|----------------------------------|
|user.config       | User configuration and settings  |
|userSearches.json | Documentation of user Searches (see EaStandardSearches.json)|
|Settings.json     | Diagram and Diagram Object Styles |

#### SQL error
The files are also accessible via hoTools, Help menu.

* %APPDATA%\Sparx Systems\EA\dberror.txt (Last SQL error, deleted before SQL is processed)
* %APPDATA%\Sparx Systems\EA\hoTools_LastSql.txt (The SQL string send to database)
* %APPDATA%\Sparx Systems\EA\hoTools_SqlTemplatesAndMacros.txt (hoTools Macros and templates, after first SQL execution)

## References

- [Hybrid Scripting](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/HybridScripting)
- [Hybrid Scripting in SPARX Community](http://community.sparxsystems.com/community-resources/1065-use-c-java-for-your-vb-script)
- [hoTools](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/hoTools)
- [SQL](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SQL)
- [Find&Replace](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/FindAndReplace)
- Settings
  * [General](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsGeneral)
  * [LineStyle](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Settings_Default_Linestyle)
  * [Toolbar](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsForToolbarsAndServices)
  * [Global Keys](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Settings-Global-Keys)
  * [SQL + Script ](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsSqlAndScript)
- [Set Diagram Style](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/DiagramGeneralStyles) 
