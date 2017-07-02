## Mark Diagram Nodes with incomplete links

Sometimes it is useful not to show all links of a Diagram Object/Node.

hoTools allows you to mark Diagram nodes with incomplete links. For example:

- Node that is complete (all links visible) with black border
- Node that has hidden links outside the diagram with yellow border
- Node that has hidden links inside the Diagram with red border

### The complete model

![](images/CompleteNessMarkerAll.png)

### Apply Completeness Marker

#### Apply Object Style
![](images/ComplenessMarkerApply.png)

#### See the result

![](images/CompleteNessMarkerExample.png)

### The Configuration

Configure your Settings.Json chapter **'DiagramObjectStyle':**:

    {

      "Name":        "CompleteNessMarker",
      "Description": "Set marker if Diagram Object/Node links aren't complete:\r\n- Black Border: Complete Node\r\n- Yellow Border: Node has hidden links outside Diagram\r\n- Red Border: Node has hidden links inside Diagram",
      "Type":        "", 
      "Style":       "",
      "Property":    "CompleteDiagram=BorderColor: Black: Yellow: Red;"
    }

You think you don't want to see a marker for a link to class outside the Diagram. Ok, just change the configuration or make a new one:

{

      "Name":        "CompleteNessMarker",
      "Description": "Set marker if Diagram Object/Node links aren't complete:\r\n- Black Border: Complete Node\r\n- Yellow Border: Node has hidden links outside Diagram\r\n- Red Border: Node has hidden links inside Diagram",
      "Type":        "", 
      "Style":       "",
      "Property":    "CompleteDiagram=BorderColor: Black: Black: Red;"
    }

### References

- [EA Layout Styles (Layout, Style)](http://sparxsystems.com/enterprise_architect_user_guide/13.0/user_interface/using_the_style_panel.html)
- [Colors](https://msdn.microsoft.com/en-us/library/office/aa212292(v=office.11).aspx)
- [hoTools](hoTools)
- [Diagram Style/Theme](DiagramNodeIncompleteLinks)
- [Diagram Style/Theme](DiagramStyles)
- [Diagram Object Style](DiagramObjectStyles)
- [Diagram Styles as Service](Services)
- [Diagram Styles on Toolbar](SettingsForToolbarsAndServices)
- [Diagram Styles on Key](Settings-Global-Keys)
- [EA Diagram Class](http://www.sparxsystems.com/enterprise_architect_user_guide/12.1/automation_and_scripting/diagram2.html)
- [EA Diagram Link Class](http://www.sparxsystems.com/enterprise_architect_user_guide/12.1/automation_and_scripting/diagramlinks.html)
- [EA Diagram Object Class](http://www.sparxsystems.com/enterprise_architect_user_guide/12.1/automation_and_scripting/diagramobjects.html)




