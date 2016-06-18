## EA SQL Macros

### General

In the [SQL Templates](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/EaSqlTemplates) you see the macros at work.

Macros are an efficient way to use EA selected items in SQL like:
- Item  (Element, Package, Attribute, Operation, #CurrentItemID#, #CurrentItemGUID#)
- Package (#Branch#, #PackageID#,#Package#)
- Diagram Elements (#DiagramElements_IDS#, #DiagramSelectedElements_IDS#)
- Attribute
- Operation
- Browser (#TreeSelectedGUIDS#)
as 
- Context Item (Single item, Package, Diagram, Element, Attribute, Operation)
- Context Element (single Element)
- Diagram Elements (multiple elements)
- Tree selected browser Elements

Also:
- Comments
- DB specific
- Wild Cards

With hoTools Templates you get runnable SQL statements for almost every macro and major EA SQL task, just a few clicks!

### Insert Macros

![](http://i.imgur.com/VDgkqKN.png)

### List of Macros
| Macro                       | Select            | Replaced by                                                    | Example                                              |
|-----------------------------|-------------------|----------------------------------------------------------------|------------------------------------------------------|
|//                           |                   | empty                                                          | // my comment										  |  
|<Search Term>                |                   | Search Term of input field (like EA)                           | where name like '<Search Term>%'                     |           
|#Branch#                     | Package           | List of package IDs (selected + nested(recursive))             | where Package_ID in (#Branch#)                       |
|#ConnectorID#                | Connector         | ID                                                             | where Connector_ID = #ConnectorID#                   |
|#ConveyedItemIDS#            | Connector         | List of conveyed items                                         | where Object_ID in ( #ConveyedItemIDS# )             |
|#CurrentElementGUID#         | Element           | GUID                                                           | where ea_guid = #CurrentElementGUID#                 |
|#CurrentElementID#           | Element           | ID                                                             | where Object_ID = #CurrentElementID#                 |
|#CurrentItemGUID#            | Item              | GUID (Note: Alias to #CurrentElementGUID#)                     | where ea_guid = #CurrentItemGUID#                    |
|#CurrentItemID#              | Item              | ID (Note: Alias to #CurrentElementID#)                         | where Object_ID = #CurrentItemID#                    |
|#DiagramElements_IDS#        | Diagram           | List of all Diagram Element                                    | where Object_ID in (#DiagramElements_IDS#)           |
|#DiagramSelectedElements_IDS#| Diagram Elements  | List of selected Diagram Elements                              | where Object_ID in (#DiagramSelectedElements_IDS#)   |
|#Package#                    | Package, sub item | Package ID from Package, Diagram, Element, Attribut, Operation | where Package_ID = #Package#                         |
|#PackageID#				  | Package, sub item | Package ID from Package, Diagram, Element, Attribut, Operation | where Package_ID = #PackageID#                       |
|#TreeSelectedGUIDS#          | Browser Items     | List of GUIDs (Diagram, Package, Element, Operation, Attribut  | where ea_guid in (#TREE_SELECTED_GUIDS#)             |
|#WC#                         |                   | SQL Wildcard like '%','*', db specific, not needed any more    | where name like '<Search Term>#WC#'                  |
|*                            |                   | SQL Wildcard, transformed into the correct DB format '*' or '%'| where name like '<Search Term>*'                     |
|%                            |                   | SQL Wildcard, transformed into the correct DB format '*' or '%'| where name like '<Search Term>%'                     |
|_                            |                   | SQL Wildcard, transformed into the correct DB format '?' or '_'| where name like '<Search Term>__'                    |
|?                            |                   | SQL Wildcard, transformed into the correct DB format '?' or '_'| where name like '<Search Term>??'                    |
|'^' or '!'                   |                   |               transformed into the correct DB format '^' or '!'|                                                      |
|#DB=ACCESS2007#              |                   | ACCESS2007 specific between #DB=ACCESS2007#..#DB=ACCESS2007#   |                                                      |
|#DB=ASA#                     |                   | ASA        specific between #DB=ASA#       ..#DB=ASA#          |                                                      |
|#DB=FIREBIRD#                |                   | FIREBIRD   specific between #DB=FIREBIRD#  ..#DB=FIREBIRD#     |                                                      |
|#DB=JET#                     |                   | JET        specific between #DB=JET#       ..#DB=JET#          |                                                      |
|#DB=MYSQL#                   |                   | MYSQL      specific between #DB=MYSQL#     ..#DB=MYSQL#        |                                                      |
|#DB=ORACLE#                  |                   | ORACLE     specific between #DB=ORACLE#    ..#DB=ORACLE#       |                                                      |
|#DB=POSTGRES#                |                   | POSTGRES   specific between #DB=POSTGRES#  ..#DB=POSTGRES#     |                                                      |
|#DB=SQLSVR#                  |                   | SQL Server specific between #DB=SQLSVR#    ..#DB=SQLSVR#       |                                                      |

