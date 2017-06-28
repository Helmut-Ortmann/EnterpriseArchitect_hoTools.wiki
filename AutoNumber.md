## Auto Number

hoTools allows you to generate an Auto Number for new created Elements. Auto Numbering is useful for:

- Requirements
- Features
- Risks
- Tests
- etc.

In Settings.json you define the rules for Auto Numbering.

![Example Auto Number](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/AutoNumberExample1.png)


### Features

- Generate new name for Name or Alias
- Define rules for Type, Stereotype (e.g. Business Requirement)
- Define format (e.g. 'B_Req:0.00.0.2')
- Drag and drop on canvas
- New generation of all or of a Type/Stereotype according to createdDate
 

**After getting the error by:**

- Show the last error
- Show the last SQL hoTools send to your database
- When the error occurs 

**Via Menu by:**

- Help,
- Show last SQL Error

## Settings.json

in Settings.json you define Auto Number parameters.

### Example
    { // Functional Requirements, Counter for name
      "ObjectType": "Requirement",
      "Stereotype": "FunctionalRequirement",
      "SqlTopMost": "select top 1 t1.Object_ID from t_object t1 where t1.object_Type = 'Requirement' AND t1.stereotype = 'FunctionalRequirement' AND t1.name like 'F_*' AND NOT t1.name like 'FunctionalRequirement*' order by t1.name desc",
      "SqlTopMostAlias": "",
      "NumberProxyChar": "0",
      "NumberStartValue": "1",
      "FormatString": "F_0.00.0.0"
    },
    {
      "ObjectType": "Requirement",
      "Stereotype": "BusinessRequirement",
      "SqlTopMost": "",
      "SqlTopMostAlias": "select top 1 t1.Object_ID from t_object t1 where t1.object_Type = 'Requirement' AND t1.stereotype = 'BusinessRequirement' AND t1.alias like 'F_*' AND NOT t1.alias like 'FunctionalRequirement*' order by t1.alias desc",
      "NumberProxyChar": "0",
      "NumberStartValue": "99",
      "FormatString": "F_0.00.0.0"
    },
    {
      "ObjectType": "Risk",
      "Stereotype": "",
      "SqlTopMost": "select top 1 t1.Object_ID from t_object t1 where t1.object_Type = 'Risk' AND t1.stereotype = NULL AND t1.name like 'R:*' AND NOT t1.name like 'Risk*' order by t1.name desc",
      "SqlTopMostAlias": "",
      "NumberProxyChar": "0",
      "NumberStartValue": "3",
      "FormatString": "R:0.00.0.0"
    },
    {
      "ObjectType": "Feature",
      "Stereotype": "",
      "SqlTopMost": "",
      "SqlTopMostAlias": "select top 1 t1.Object_ID from t_object t1 where t1.object_Type = 'Feature' AND t1.stereotype = NULL AND t1.alias like 'FE:*' AND NOT t1.alias like 'Feature*' order by t1.alias desc",
      "NumberProxyChar": "4",
      "NumberStartValue": "1",
      "FormatString": "FE:4.44.4.4"
    }
    ]


### References

* [Menu Spec/Specification](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/MenuSpecification)
