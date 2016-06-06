## EA SQL Macros

Macros are an efficient way to use EA selected items in SQL like:
- Element
- Package
- Diagram
- Attribute
- Operation
as 
- Context Item (single item, Package, Diagram, Element, Attribute, Operation)
- Context Element (single Element)
- Diagram Elements (multiple elements)
- Tree selected browser Elements

With hoTools Templates you get runnable SQL statements for almost every macro and major EA SQL task.

| Macro                    | Select   | Replaced by                                         | Example                                    |
|--------------------------|----------|-----------------------------------------------------|--------------------------------------------|                
|#Branch#                  | Package  | List of package IDs (selected + nested(recursive))  | where package_ID in (#Branch#)             |
|#ConnectorID#             | Connector| ID                                                  | where connector_ID = #ConnectorID#         |
|#ConveyedItemIDS#         | Connector| List of conveyed items                              | where o.Object_ID in ( #ConveyedItemIDS# ) |
|#CurrentElementGUID#      | Element  | GUID                                                | where o.ea_guid = #CurrentElementGUID#     |
|#CurrentElementID#        | Element  | ID                                                  | where o.object_ID = #CurrentElementID#     |
|#CurrentItemGUID#         | Item     | GUID (Note: Alias to #CurrentElementGUID)           | where o.ea_guid = #CurrentItemGUID#        |
|#CurrentItemID#           | Item     | ID (Note: Alias to #CurrentElementID)               | where o.Object_ID = #CurrentItemID#        |

