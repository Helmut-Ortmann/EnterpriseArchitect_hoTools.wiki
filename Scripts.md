## Script

- Run your Script by pressing a [Global Keys](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Settings-Global-Keys) combination like CTRL+F1
- Run your Script by clicking on a [Toolbar](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Toolbar) Button
- Run your Scripts with the results of your [SQL](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SQL) Query. 
- Run [SQL](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SQL) Query from Script
- Supported: VB Script, JScript or JavaScript

### Script preconditions
- Script contains one line 'EA-Matic
- First parameter: EA Object (Element, Package, Diagram,..)
- Second parameter: EA Object type as eNumeration (otElement, otPackage, otDiagram, otAttribute, otOperation)
- see [Example VB Scripts](#demo-vb-scripts)
- see [Load Example VB Scripts](#load-example-vb-scripts)

### Run SQL from Script

You can run the hoTools SQL files from Script by using hoTools as COM server. See: [hoDemoRunSql](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/hoDemoRunSql) 

###Run your Script with the results of one of your SQL Queries
With that you can easily perform your task by your script in your preferred language on the result set.

- Create your [SQL](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SQL) Query. 
- Choose your script to run on the Query results
- Run your Query (CTRL+R, Icon on Toolbar, Context Menue, Buttons)

![](http://i.imgur.com/AU40RPo.png)

### Load Example VB Scripts

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/ScriptLoadStandardSripts.png)

- Load Standard Scripts
  - File, LoadStandardScripts
    - Loads hoTools ScriptGroup
    - hoDemo2Par   (Run Script on SQL results)
    - hoDemo3Par   (Run Script on SQL results)
    - hoDemoRunSql (Run SQL from Script)

### Demo VB Scripts 
 - [hoDemo2Par](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/hoDemo2Par)
 - [hoDemo3Par](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/hoDemo3Par)
 - [hoDemoRunSql](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/hoDemoRunSql)
 - see [Load Example VB Scripts](#load-example-vb-scripts)

The easiest way is just to copy them and change according to your needs.

### Rules for Scripts
- Contains line with (compatible to Geert Bellekens VBScript-Library) :
  - 'EA-Matic 
- Query results contain (also best practice for almost all EA Searches you develop)
  - Column 1: AS CLASSGUID (ea_guid)
  - Column 2: AS CLASSTYPE (object_type, diagram_type, 'Package', 'Attribute', 'Operation')
- 2 or three parameters
  - par1: EA model item according to GUID in your Search (Package, Diagram, Element,..)
  - par2: EA Object type as eNum (otElement, otPackage, otDiagram, otAttribute, otOperation)
  - par3 (optional): The hoTools Model object which will give you advanced features, future use 
- Make sure your SQL returns only one GUID per row!






### Thanks

Thanks a lot to Geert Bellekens and his
- Navigator (Most Script related Code comes from him)
- VBScript Library
  - Powerfull Scripts
  - Easy way to administer your Scripts   
from GitHub

