## Port

Ports are powerful means to define a structure with specified points of interactions (Ports). The Port type is the specification of the interaction point. hoTools also works for:

- SysML Part
- Activity Parameter (no type supported)
- Action Pin (no type supported)

hoTools support the following features:

- Button to show/hide Port, Parameter, Action Pin (all on the diagram, of selected nodes)
- Button to show/hide Port, Parameter, Action Pin Label Name (all on the diagram, of selected nodes)
- Button to show/hide Port Type (all on the diagram, of selected nodes)
- Buttons to move Port or Port Label

### Port show/hide

It works for
- Ports
- Required Interfaces
- Provided Interfaces

If Ports contain Ports, Interfaces than make the port resizable (Right Click, Advanced, Port Size Customable).

Give it a try!

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/PortInAction.png)
![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/RequiredProvidedInterface.png)


The Port features were mostly intended for embedded systems. Behind the scene are feature to support AUTOSAR receive/ send Ports. If you need such things, ask me. 

| Button Name | Description                                |
|-------------|--------------------------------------------|
| SP          | **S**how **P**ort + [Port Synchronization](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/PortSynchronization), Parameter, Action Pin   |
| HP          | **H**ide **P**ort, Parameter, Action Pin   |
| SPL         | **S**how **P**ort **L**abel / Name , Parameter, Action Pin|
| HPL         | **H**ide **P**ort **L**abel / Name, Parameter, Action Pin|
| SPT         | **S**how **P**ort **T**ype                 |
| HPT         | **H**ide **P**ort **T**ype                 |

Select:

- Nothing ==> Run for all Diagram Node 
- Diagram Node ==> Run for selected Diagram Nodes

### Part Port Synchronization

**SP** Show Port, supports the synchronization of Ports between a Block/Class Ports and its Parts. 

See [Port Synchronization](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/PortSynchronization)




### Advanced Features

- [Locate Port Type](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/LocateType)
- [Locate Part Type](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/LocateType)
- Copy Ports 
- Delete Ports
- Connect Ports
  - Connect Ports between Items (with the same name, select Element or Ports)
  - Connect Ports inside Items (with the same name, select Elements)
- Make Connectors: Unspecific direction
- Show
  - Show Ports on Diagram
  - Show receiving Ports left, sending Ports right
- Remove Ports from Diagram
- Show / Hide Port Label
  - Show Port Label
  - Hide Port Label
- Move Port Labels
  - Move Port Labels to Left Position (jump)
  - Move Port Labels to a right Position (jump)
  - Move Port Labels a bit left
  - Move Port Labels a bit right
- Move Ports
  - Move Ports a bit left (round the corner!)
  - Move Ports a bit right (round the corner!)
  - Move Ports a bit up (round the corner!)
  - Move Ports a bit down (round the corner!)

**Try it, feel it!**
### Mouse Clicks on hoTools

![](http://i.imgur.com/sVAT5BE.png)

### Menu Ports on hoTools
![](http://i.imgur.com/SqhDJnO.png)

### Configure

See: [Settings General](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsGeneral)

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/SettingsPortParameterPin.png)


## References
- [Locate Type](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/LocateType)
- [Port Synchronization](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/PortSynchronization)
- [Settings General](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsGeneral)
