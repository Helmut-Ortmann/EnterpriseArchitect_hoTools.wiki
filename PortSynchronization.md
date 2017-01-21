## Port Synchronization
### Principle

Port synchronization works for parts that are typed by a classifier (Class, Block). In this situation, EA ensures consistency between ports of the part and its type (Class, Block). It is possible to add ports to a part manually. Manually adding ports is dangerous regarding consistency.

You can create a part without EA generating its ports.

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/PartPortSynchronization.png)

The picture shows the synchronization of EA from Block (Block2) to all its parts (here nameless Part with type Block2).

### Feature Show Port / Synchronization

The feature: 

- **SP** Show Port

synchronizes Part with its Class/Block and links them to the defining port of the Class/Block.

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/PortInAction.png)
 

### Configuration

File, Settings General

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/SettingsPortParameterPin.png)

The following table show the mechanism of synchronization and handling of deleted Ports in the Port type (Class/Block).

| Option                   | Description                                              |
|--------                  |----------------------------------------------------------|
| Off                      | Don't syncronize Ports                                   |
| Only add Ports           | Ports are only added, manually added Ports are remaining |
| Mark Ports as Deleted    | Add suffix "_DeleteMe" to Port name                      |
| Delete                   | Delete Port                                              |                         


