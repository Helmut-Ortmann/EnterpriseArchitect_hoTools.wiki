# Port Show & Hide

You want to handel show and hide for

- Port, Pin, Parameter
- Required and Provided Interface
- Label
- Type

with a Click?

## Features

hoTools support the following features:

- [Port summary](Port)
- [Show and Hide Port ('SP', 'HP', 'SPL', 'HPL', 'HPT')](PortShow)
- [rotate Port Label ('RL')](RotateLabel)
- [Default Port Label layout ('AL', 'AL2')](PortLabel)
- [Move Port ('<L','>L', '/\L','\/L')](PortMove)
- [Move Port Label ('<L','>L', '/\L','\/L')](MoveLabel)
- [Locate Part or Port Type](LocateType)

## Pictures Show & Hide

![](images/PortInAction.png)
![](images/RequiredProvidedInterface.png)

## Procedure

1. Select Classifiers (Activity, Action, Class, Block,..)
2. Click 'SP'=Show Port, 'HP'=Hide Port, 'SPL'=Show Port Label, 'HPL'=Hide Port Label, 'HP'=Hide Port, 'SPT'=Show Port Type, 'HPT'=Hide Port Type

## Description

The Port features were mostly intended for embedded systems. Behind the scene are feature to support AUTOSAR receive/ send Ports. If you need such things, ask me. 

| Button Name | Description                                |
|-------------|--------------------------------------------|
| SP          | **S**how **P**ort + [Port Synchronization](PortSynchronization), Parameter, Action Pin   |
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

See [Port Synchronization](PortSynchronization)



### Configure

See: [Settings General](SettingsGeneral)

![](images/SettingsPortParameterPin.png)


## References
- [Locate Type](LocateType)
- [Port Synchronization](PortSynchronization)
- [Settings General](SettingsGeneral)
- [Port handling](Port)
- [Port move](hoTools#hoTools-full)
- [General Settings](SettingsGeneral)
