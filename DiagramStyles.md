## Diagram Style

In preparation!

**Just select, chose Style, run **

You can set your default Diagram Styles in EA via Settings, Project Template Package Diagrams. 

If you want to use different Diagram Styles in different circumstances you can define Diagram Styles by hoTools. The features are:

- Define arbitrary amount of Diagram Styles
- Define Diagram Styles in Settings.json
- Set the Diagramstyle by:
  - Dialog (Do, Diagram Style recursive; Do, Diagram Style)
  - 2 General Diagramstyles to use with Toolbar(Buttons) or Keys 
  - Select Diagrams by: Package recursive, Package, Element, Diagrams, Digram Types     

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/DigramStyles.png)

hoTools allows you to sort your Features:

- Attributes
- Methods/Operations

by click on the arrow up or down. If you don't see the arrows goto [Settings General](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsGeneral).


## Configure

- [2 Diagram Styles on Toolbar](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsForToolbarsAndServices)
- [2 Diagram Styles on Key](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Settings-Global-Keys)

### Example

    { 
      "Name": "Default 1",
      "Description": "All Diagram Types:\r\nAttributes/Operations with return type and Parameter=Name,Type, No Notes, Scale to fit 1 page",
      "Type": "",
      "PDATA": "HideAtts=0, HideOps=0, OpParams=2, ShowOpRetType=1, PPgs.cx=1, PPgs.cy=1, ScalePI=1",
      "StyleEX": "ShowNotes=0"
    },
    { 
      "Name": "Default 2",
      "Description": "Requirements, Hide Attributes/Operations, Show Notes, Scale to fit 1 page",
      "Type": "Custom=Requirements, Logical (Class Block Definition):\r\nNo Attributes, Operations",
      "PDATA": "HideAtts=0, HideOps=0, PPgs.cx=1, PPgs.cy=1, ScalePI=1",
      "StyleEX": "ShowNotes=1"
    },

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

Use the first word of the Diagram Type. 

Usually you only need to use a significant Part of the Diagram Name. E.q. Req instead of Requirements. Case doesn't matter.

- 'xxxxxx'  First word of EA Diagram Type for EA Standard Diagrams ('Logical', 'Sequence', 'Activity',..)
- 'Custom=xxxx' xxxx Name of the Custom Diagram like 'Requirements'


### PDATA

Currently you can put the styles in PDATA or StyleEx. This maybe change later.

  - "HideAtts=1"   Hide Attributes
  - "HideOps=1"    Hide Operation
  - "HideProps=1"  Hide Properties
  - "HideParents=1" 
  - "HideRel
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

Currently you can put the styles in PDATA or StyleEx. This maybe change later.

  - "AdvancedElementProps=1"
  - "AdvancedFeatureProps=1"
  - "AdvancedConnectorProps=1"
  - "AttPkg=0"
  - "DocAll=0"
  - "ExcludeRTF=0"
  - "HideQuals=1"  Hide Qualifier
  - "ShowMaint=0"
  - "ShowNotes=1"   Show Notes
  - "ShowOpRetType=1"
  - "ShowTests=0";
  - "SuppressedCompartments=
  - "SuppConnectorLabels=0"
  - "Theme=:119" (not yet supported)
  - "VisibleAttributeDetail=0"  Type+Name"
  - "VisibleAttributeDetail=1"  Name"


## References

- [hoTools](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/hoTools)
- [2 Diagram Styles as Service](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Services)









