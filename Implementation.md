## Implementation 

Here you find information related to understand and enhance the implementation.

### IDE: Vissual Studio 2015 Community

VS2015 sollte als Administrator gestartet werden damit VS die COM *.dlls richtig registrieren kann!

### Structure

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/DependenciesGraph.png)

| Projects | Description | Addin Tab |
|--------|-------------|-----------|
|ActiveX | MainWindow |'hoTools'|
|AddinClass| Basic class to register Addin by EA| | 
|AddinFramework| Geert Bellekens Framework, modified||
|DuoVia.FuzzyStrings| Fuzzy Search algorithm from Duovia Inc.||
|EaServices| Reusable services ||
|FindAndReplace| Find and Replace| 'Find'|
|QueryGui| SQL + Script | 'SQL' and 'Script'|
|Setup| WIX project to create a Windows installer *.msi||
|Util| Utilities||   

### Needed

| Name        | Description                          | *.dll|
|-------------|--------------------------------------|------|
| Interop.EA.dll| EA DLL to connect .NET to COM (SPARX). Use from your EA Installation (not delivered!)|Interop.EA.dll|
| Json.NET    | JSON framework for .NET              |Newtonsoft.Json.dll|
| WIX TOOLSET | To create Windows installer package  ||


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
users\<userName>AppData\Roaming\Apps\ho\hoTools\user.config

#### SQL error
The files are also accessable via hoTools, Help menu.
  
* %APPDATA%\Sparx Systems\EA\dberror.txt (Last SQL error, deleted before SQL is processed)
* %APPDATA%\Sparx Systems\EA\hoTools_LastSql.txt (The SQL string send to database)
* %APPDATA%\Sparx Systems\EA\hoTools_SqlTemplatesAndMacros.txt (hoTools Macros and templates, after first SQL execution)
