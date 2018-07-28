## Show nested Requirements

Show nested elements like requirements (e.g. [ReqIF for EA](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoReverse/wiki/ReqIf), DOORS):

-  Add-In Search to show nested Elements with indentations for each level.
   -  You can configure an EA Search to use this implemented Add-In Search with hoTools
      -  Fullname: 'hoTools.AddInSearchObjectsNested' 
-  [Service](Services) to [configure](SettingsForToolbarsAndServices) the Add-In Search 'Show nested Elements of Package/Element' on a Button

With hoReverse you can [import](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoReverse/wiki/ReqIf)/[roundtrip](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoReverse/wiki/ReqIF_Roundtrip) [ReqIF](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoReverse/wiki/ReqIf)

### Example Show nested Elements

![](images/ShowNestedElements.png)

### Usage

-   One of:
    -   Select Package, Run
        - The content of the Package is shown as nested list
    -   Select Element, Run
    -   &lt;Search Term> contains list of comma separated GUIDs of Elements/Packages
        -  {C3C2B7BD-D8DF-4920-80EF-843D15765B37}, {84CE3FAD-58ED-4be4-8040-35E7EF3F2BC1}
        -  Remember: GUID is a [Service](Services) you can easily [configure](SettingsForToolbarsAndServices) on a Button to copy GUID of selected item to Clipboard
    -   Configure as 'My Searches' with your beloved Search Name
        -  Add-In Search
        -  hoTools.AddInSearchObjectsNested
        ![](images/MyAddInSearchNestedElements.png)

### Configure

![](images/ConfigureShowNestedElements.png)


These functions are implemented as hoTools [Services](Services) and can used by
- [Settings Keys](Settings-Global-Keys)
- [Settings Toolbar Buttons](SettingsForToolbarsAndServices)

You have to Switch on EA Security to use this functionality.

## Configure

File,
 
- [Settings Keys](Settings-Global-Keys)
- [Settings Toolbar](SettingsForToolbarsAndServices)


![](images/SettingsToolbar.png)


## References


- [ReqIF for EA](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoReverse/wiki/ReqIf)
- [Services](Services)
- [Settings Keys](Settings-Global-Keys)
- [Settings Toolbar](SettingsForToolbarsAndServices)







