## Script

Run your Scripts (VB Script, JScript or JavaScript) with the results of your [SQL](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SQL) Query. 

With that you can easily perform your task by your script in your preferred language on the result set.

### Load Standard VB Scripts

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/ScriptLoadStandardSripts.png)

- Load Standard Scripts
  - File, LoadStandardScripts
    - Loads hoTools ScriptGroup
    - hoDemo2Par
    - hoDemo3Par

### Demo VB Scripts 
 - [hoDemo2Par](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/hoDemo2Par)
 - [hoDemo3Par](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/hoDemo3Par)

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



###Run your Script with the results of one of your SQL Queries
![](http://i.imgur.com/AU40RPo.png)

###Load Standard Scripts to get some experiences
![](http://i.imgur.com/EJNsoSq.png)

### Thanks

Thanks a lot to Geert Bellekens and his
- Navigator (Most Script related Code comes from him)
- VBScript Library
  - Powerfull Scripts
  - Easy way to administer your Scripts   
from GitHub

