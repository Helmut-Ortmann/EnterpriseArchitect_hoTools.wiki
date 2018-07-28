## Services

hoTools defines Services you can use as:

- [Global Keys](GlobalKeys)
- [Toolbar Buttons](Toolbar)

![](images/ToolbarWithService.png)

Examples are:

- [Create Activity for Operation](CreateActivityForOperation)
- [Diagram Styles](DiagramGeneralStyles)
- [Bulk Element change](BulkEaItemChange)
- Copy GUID, Name/Guard, Stereotype, FQ (Full Qualified Name) to Clipboard
- [Favorites](Favorite)
- [Lock/Unlock Package](Lock)
- [Port Management](Port)
- etc.


Services are features you may use by:

* [10 possible Toolbar Buttons](Toolbar)
* [Global Keys](GlobalKeys)

### Boost your Reviews


#### GUID

Locate the GUID Service on a Button. Click on the Button and insert the GUID in your review document by simple CTRL +V (Insert).

To find the location in EA use the hoTools [Search](ExecuteSearch) 'Quick Search'. Insert the GUID from Clipboard copy it into the <Search Term>. E.g. Double Left Click does the job and shows the wanted element.

Note: You find 'Quick Search' in [MdgBasic](MdgBasic) shipped with hoTools. 

![Review with GUID](images/Review.png)

#### Full Review Information

Select EA item and Click on 'R'
![](images/ServiceReview.png)

The Clipboard contains:
````
Requirement='1 Headline A_1 ' {C3C2B7BD-D8DF-4920-80EF-843D15765B37}
````

Configure Review 'R' on a Button
![](images/ConfigureButtonReview.png)

### Specify Service
A service contains:

* Name
* Description which is used as Tooltip

### Assign service 
You can assign Services to:

* [Toolbar buttons](SettingsForToolbarsAndServices) (5 buttons currently available)
* [Global Keys](Settings-Global-Keys)

### List of services
A lot of services are to special for general usage. Therefore only the most important Services are listed below. Feel free to explore them or make proposals for useful new services.
 
| Name                           | Description                                                       |
|--------------------------------|-------------------------------------------------------------------|
| [Add selected item to Favorite](Favorite)  | Add the selected item to Favorites  (Diagram, Package, Element)   |  
| [Bulk change Diagram 'Style 1'](DiagramStyles) | Apply the Diagram Style/Theme 1 to the selected (Diagram, Package, Element) | 
| [Bulk change Diagram 'Style 2'](DiagramStyles) | Apply the Diagram Style/Theme 2 to the selected (Diagram, Package, Element) | 
| [Bulk Element change](BulkEaItemChange) | Apply the Element changes according to BulChange settings in settings.json |                                                               
| Check in                       | Checkin package with Version Control                              |
| Check out                      | Checkin package with Version Control                              |
| Check in with get latest       | It updates VC macros, usage in documentation for Version, user,.. |
| Copy selected item GUID to clipboard | Select Element, Package,... Click and hoTools copies the GUID on Clipboard |
| Copy selected item FQ to clipboard | Select Element, Package,... Click and hoTools copies the FQ (Full Qualified Name) name on Clipboard |
| Copy selected item GUID to clipboard | Select Element, Package,... Click and hoTools copies the GUID on Clipboard.  |
| Copy selected item ID to clipboard | Select Element, Package,... Click and hoTools copies the ID on Clipboard.  |
| Copy selected item Review information to clipboard | Select Element, Package,... Click and hoTools copies Name, Type, GUID on Clipboard.  |
| Copy selected item Stereotypes to clipboard | Select Element, Package,... Click and hoTools copies the Stereotypes on Clipboard.  |
| [Create Activity for Operation](CreateActivityForOperation)  | Activity Diagram, Activity with parameters,..                     |
| [Change Diagram Object 'Style 1'](DiagramObjectStyles) | Apply the Diagram Object Style 1 to the selected Diagram Objects/Nodes | 
| [Change Diagram Object 'Style 2'](DiagramObjectStyles) | Apply the Diagram Object Style 2 to the selected Diagram Objects/Nodes | 
| [Change Diagram Link 'Style 1'](DiagramLinkStyles) | Apply the Diagram Link/Connector Style 1 to the selected Diagram Links/Connectors (select also nothing or Nodes)| 
| [Change Diagram Link 'Style 2'](DiagramLinkStyles) | Apply the Diagram Link/Connector Style 2 to the selected Diagram Links/Connectors (select also nothing or Nodes) |                                                                
| Find name of selected Item, copy to clipboard | Select Element, Package,... Click,run Search "Quick Find" with item name |
| Find usage of selected item    |                                                                   |
| Get Version Control State      | Get Version Control State of selected Package                     |
| Handle embedded elements       | Like port (left, right, up, down,..)                              |
| Hide [Port](Port), Parameter, Pins     | Select Diagram or Node. The structural/embedded Element is hidden |
| Hide [Port](Port), Parameter, Pins Label| Select Diagram or Node. The structural/embedded Element Label is hidden |
| [Hide Port](Port) Type                 | Select Diagram or Node. The Port Type is hidden                   |
| [Lock selected Item](Lock)             | Lock the selected Item (Package, Diagram, Element)                |
| [Lock selected Package recursive](Lock)| Lock selected Package recursive                                   |
| Scan XML and reconcile (VC)    | If you use private repositories do it from time to time           |
| [Remove item from Favorite](Favorite)      | Remove selected item from Favorite                                |
| [Show nested elements](ShowNestedElements) like requirements | Show nested elements like Requirments with indentation in the Search Window |
| Show [Favorites](Favorite)                 | Run EA Search to see all Favorites                                |
| Show Folder of (*.xml,code,..) | Select package                                                    |
| Show [Port](Port), Parameter, Pins     | Select Diagram or Node. The structural/embedded Element is shown  |
| Show [Port](Port), Parameter, Pins Label| Select Diagram or Node. The structural/embedded Element Label is shown |
| Show [Port](Port) Type                 | Select Diagram or Node. The Port Type is shown                    |
| Unlock all locked Items by user| Unlock all locked items by current user (Package, Diagram, Element|
| [Unlock selected Item](Lock)           | Unlock the selected Item (Package, Diagram, Element)              |
| [Unlock selected Package](Lock)        | Unlock selected Package                                           |
| [Unlock selected Package recursive](Lock)| Unlock selected Package recursive                               |
| Update Version Control State   | Update Version Control state of selected package (recursive)      |  
| ...                            | and a lot more                                                    |

### Configuration / Settings

![](images/ExampleHoToolsServices.png)

- [Settings Global Keys](Settings-Global-Keys)
- [Settings Toolbar](SettingsForToolbarsAndServices)


### Need Services

If you need Services just contact me.

## References

- [Create Activity for Operation](CreateActivityForOperation)
- [Bulk Element change](BulkEaItemChange)
- [Diagram Style/Theme](DiagramStyles)
- [Diagram Nodes/Objects Style](DiagramObjectStyles)
- [Diagram Link/Connector Style](DiagramLinkStyles)
- [Favorites](Favorite)
- [Global Keys](GlobalKeys)
- [Lock/Unlock](Lock)
- [Port](Port)
- [ReqIF for EA](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoReverse/wiki/ReqIf)
- [Settings Global Keys](Settings-Global-Keys)
- [Settings Toolbar](SettingsForToolbarsAndServices)
- [Toolbar Buttons](Toolbar)
- [MdgBasic: Basic Searches and more](MdgBasic)
- [MdgCompilation: Advanced Searches and more](MdgCompilation)
