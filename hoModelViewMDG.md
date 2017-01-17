## MDG hoModelView

An MDG to show:

*  Usage of Model Views 
*  Finding Diagrams
*  Structure Searches and ModelViews as MDG

For more information see also the SPARX Community Resource from Dr. Konrad Wieland:

- [Model Views in SPARX Community](http://community.sparxsystems.com/community-resources/1023-fast-access-to-each-diagram-in-enterprise-architect)

### Example Model View

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/hoModelView.png)

### Example Switch on/off MDG or Search categories

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/hoModelViewSwitchOnOff.png)

### Example Categories in EA Model Search

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/SearchCategory.png)

### Searches

Use:

- wild card '#WC#'
- '&lt;Search Term>'

to make universal usable searches. See the following examples.


#### Class Diagrams
    SELECT ea_guid AS CLASSGUID,  Diagram_Type AS CLASSTYPE, Name, [Version], 
          Author, Stereotype, CreatedDate, Diagram_Type, ModifiedDate
    FROM t_diagram
    where t_diagram.Diagram_Type = 'Logical' AND 
          name like "<Search Term>#WC#" 
    ORDER BY Name`    

#### Recent Elements
    select o.ea_guid AS CLASSGUID, o.object_type AS CLASSTYPE,
           o.Name AS Name,o.object_type As Type,
           ModifiedDate As NewerAs, Author, * 
    from t_object o
    where o.object_type in 
       (
          "Artifact","Class","Requirement","Component", "UseCase","Package","Action",
          "Activity","State","Actor","Event","Trigger","StateMachine","Signal",
          "Sequence","Port","Part","Package","Object","Note","Interface","Interaction","InteractionFragment","InteractionOccurence", "Collaboration","DataType","Signal","Sequence" 
       )  AND
       ModifiedDate > #Now - <Search Term>#    
    ORDER BY o.ModifiedDate Desc

### Manage MDG Technologies

[SPARX: Manage MDG Technologies](http://sparxsystems.com/enterprise_architect_user_guide/13.0/modeling_tools/manage_mdg_technologies.html)

### Installation

In users\<userName>AppData\Local\Apps\hoTools\ you find the MDG 'hoModelViewsMDG.xml'. To install it see:

- [Import MDG Technology to Model](http://sparxsystems.com/enterprise_architect_user_guide/13.0/modeling_tools/importmdgtechnologies.html)

### Reference

- [MDG](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/MDG) 
   * [hoMdgBasic](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/MdgBasic)
   * [hoMdgCompilation](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/MdgCompilation)
   * [hoModelView](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/hoModelViewMDG)
- MDG
  - [SPARX: Import MDG Technology to Model](http://sparxsystems.com/enterprise_architect_user_guide/13.0/modeling_tools/importmdgtechnologies.html)
  - [SPARX: Manage MDG Technologies](http://sparxsystems.com/enterprise_architect_user_guide/13.0/modeling_tools/manage_mdg_technologies.html)








