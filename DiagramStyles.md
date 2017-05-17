## Diagram Style (bulk change)

You can change:

- [Diagram Style/Theme](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/DiagramStyles)
- [Diagram Object Style](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/DiagramObjectStyles)

by

- Do Menu, Bulk Change..
- Button on Toolbar (configurable)
- Key (configurable)


If you want to use different Diagram Styles in different circumstances you can **bulk change Diagram Style** by hoTools. The features are:

- Select Package, Element, Diagram
  - Menu, Do, Bulk change Diagram/Theme Recursive
  - Menu, Do, Bulk change Diagram/Theme
  - 2 General Diagramstyles to use with Toolbar(Buttons)
  - 2 General Diagramstyles to use with Keys 
- Define arbitrary amount of Diagram Styles
- Define Diagram Styles in Settings.json  

Note:

- Changing Diagram Style works only after the first thing is on the diagram
- You can set your default Diagram Styles in EA via Settings, Project Template Package Diagrams. 

### Diagram Style/Theme via Menu

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/DiagramStyles.png)

### Diagram Style/Theme via Button

You may assign the two services

- Bulk change Diagram to 'Style 1'
- Bulk change Diagram to 'Style 2'

by 

- [File, Settings Toolbar](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsForToolbarsAndServices)

to a button to quickly apply the changes.

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/DiagramStyleButton.png)

### Diagram Style/Theme via Key

You may assign the two services

- Bulk change Diagram to 'Style 1'
- Bulk change Diagram to 'Style 2'

by

- [File, Settings Global Keys](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Settings-Global-Keys)

to a Key to quickly apply the changes.

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/DiagramStyleKey.png)





## Configure

- [2 Diagram Styles on Toolbar](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsForToolbarsAndServices)
- [2 Diagram Styles on Key](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Settings-Global-Keys)

### Example
    { 
      "Name": "Default 1 (simple, with Notes)",
      "Description": "Simple:\r\n-Notes\r\n- no Attributes\r\n- no Operations",
      "Type": "",
      "PDATA": "HideAtts=1, HideOps=1, PPgs.cx=1, PPgs.cy=1, ScalePI=1",
      "StyleEX": "ShowNotes=1"
    },
    { 
      "Name": "Default 2 (elaborate, without Notes)",
      "Description": "No Attributes, Notes",
      "Type": "",
      "PDATA": "HideAtts=1, HideOps=1, OpParams=2, ShowOpRetType=1, PPgs.cx=1, PPgs.cy=1, ScalePI=1",
      "StyleEX": "ShowNotes=0"
    },
    { 
      "Name": "My Requirements",
      "Description": "No Attributes, Notes",
      "Type": "Cust=Requirements",
      "PDATA": "HideAtts=0, HideOps=0, OpParams=2, ShowOpRetType=1, PPgs.cx=1, PPgs.cy=1, ScalePI=1",
      "StyleEX": "ShowNotes=1"
    },
    {
      "Name": "My Test Domain",
      "Description": "No Attributes, Notes",
      "Type": "Cust=Test",
      "Pdata": "HideAtts=1, HideOps=1, PPgs.cx=1, PPgs.cy=1, ScalePI=1, Theme=Parchment:113",
      "StyleEX": "ShowNotes=0"
    },
    {
      "Name": "My special Diagrams (User, Documents)",
      "Description": "My special Diagrams:\r\n-User\r\n-Documents",
      "Type": "Cust=User, Cust=Document",
      "Pdata": "HideAtts=1, HideOps=1, PPgs.cx=1, PPgs.cy=1, ScalePI=1",
      "StyleEX": "ShowNotes=1"
    }

### Location

  - c:\users\<user>\AppData\Local\Apps\hoTools\Settings.json   Delivery settings
  - c:\users\<user>\AppData\Roaming\ho\hoTools\Settings.json   Current settings

### General

You can use comma separated lists for:

- Type
- PDATA
- StyleEx

### Name

hoTools shows the Name in dialogs to set the Diagram Style

### Description 

hoTools shows the Description as Tooltip. It's also a good idea to have a bit of documentation.

Use '\r\n' if you want LineFeeds.


### Diagram Type

A list of comma separated strings to match the EA/MDG diagram type. Customer Diagrams have the prefix: 'Cust='.

Nothing means all diagrams. You only need to use a matching part of the whole Diagram name. E.g.:
- 'Cust=Requirement' instead of 'Cust=MDGDgm=Extended::Requirements'.  

You can find the full Customer Diagram Type in the column 'StyleEx' of table 't_diagram'.

Some EA Diagram Types:
- Standard
  - Activity 
  - Logical
  - Sequence
- Custom
  - Cust=MDGDgm=SysML1.4::BlockDefinition
  - Cust=MDGDgm=SysML1.4::InternalBlock
  - CustMDGDgm=Extended::Business Modeling
  - Cust=MDGDgm=Extended::Test Domain
  - Cust=MDGDgm=Extended::Dashboard
  - Cust=MDGDgm=Extended::Data Modeling
  - Cust=MDGDgm=Extended::Maintenance
  - Cust=MDGDgm=Extended::ModelDocument
  - Cust=MDGDgm=Extended::Requirements
  - Cust=MDGDgm=Extended::User Interface

### Properties

The Property styles are linked to EA API functions or SQL. For details see the EA API Description of 'Diagram Class'. 

  - cx=nnn; (default=800)
  - cy=nnn; (default=1100)
  - HighLightImports=bool; (true or false)
  - Orientation=x;  (L=Landscape, P=Portrait)
  - Scale=nnn; (default=100=100%, looks that it needs a reload of the project)
  - ShowBorder=bool; (true, false)
  - ShowDetails=n; (1=Show, 0=Hide)
  - ShowForeign=n; (Namespace: 0= don't show if foreign, 1= show if foreign 
  - ShowPackageContents=bool; (true, false)
  - ShowPrivate=bool; (true, false)
  - ShowProtected=bool; (true, false)
  - ShowPublic=bool; (true, false)


### PDATA

Have a look in the table t_diagram column 'PDATA' for possible values. If there is also an '[Advanced](#Advanced)' Style prefer this one.

Currently you can put the styles in PDATA or StyleEx. This maybe change later.

  - "HideAtts=1"   Hide Attributes
  - "HideOps=1"    Hide Operation
  - "HideProps=1"  Hide Properties
  - "HideParents=1" 
  - "HideRel=1"
  - "HideStereo=1  Hide Stereotypes
  - "HideEStereo=1 Hide Extended Stereotypes
  - "OpParams=2"   0=no Type, no Name, 1=Name, 2=Type and Name
  - "PPgs.cx=1"    Pages in x direction
  - "PPgs.cy=1"    Pages in y direction
  - "ScalePI=1"    Scale to fit one page
  - "ShowCons=0"
  - "ShowIcons=1"
  - "ShowShape=1"
  - "ShowSN=0"
  - "ShowTags=0"
  - "ShowReqs=0"
  - "SuppCN=0"
  - "UseAlias=1"

### StyleEx

Have a look in the table t_diagram column 'StyleEx' for possible values.If there is also an '[Advanced](#Advanced)' Style prefer this one.

Currently you can put the styles in PDATA or StyleEx. This maybe change later.

  - "AdvancedElementProps=1"
  - "AdvancedFeatureProps=1"
  - "AdvancedConnectorProps=1"
  - "AttPkg=0"
  - "DocAll=0"
  - "ExcludeRTF=0"
  - "HideQuals=1"  Hide Qualifier
  - "ShowAsList=1"
  - "ShowMaint=0"
  - "ShowNotes=1"   Show Notes
  - "ShowOpRetType=1"
  - "ShowTests=0";
  - "SuppressedCompartments=
  - "SuppConnectorLabels=0"
  - "Theme=:119"   Thema and the list of applied features (119)
  - "VisibleAttributeDetail=0"  Type+Name"
  - "VisibleAttributeDetail=1"  Name"


## References

- [hoTools](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/hoTools)
- [Diagram Style/Theme](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/DiagramStyles)
- [Diagram Object Style](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/DiagramObjectStyles)
- [2 Diagram Styles as Service](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services)
- [2 Diagram Styles on Toolbar](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsForToolbarsAndServices)
- [2 Diagram Styles on Key](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Settings-Global-Keys)









