## AddInSimple

A simple ready to use [Add-In](AddIn) to show, learn how to develop and deploy your Add-In. Beside seeing a simple Add-In at work it show some running features:

- Use [LINQ to SQL](LinqToSql) to get almost everything from EA models
- [Shape Scripts](addinshapescript): Example to visualize information with [Shape Scripts](addinshapescript) and Add-In extensions
- [Add-In Search](AddInModelSearch): Example of an [Add-In Search](AddInModelSearch)
- [LINQPad](LinqPad): Example how to run [LINQPad](LinqPad) queries from your Add-In



### Features

AddInSimple is part of hoTools and shows basic features to develop your Add-Ins with:

- Structure of a simple Add-In
- [LINQ to SQL](LinqToSql): Use [LINQ to SQL](LinqToSql) to get almost everything from EA
- [Shape Scripts](addinshapescript): Example to visualize information with [Shape Scripts](addinshapescript) and Add-In extensions
- [Add-In Search](AddInModelSearch): Example of an [Add-In Search](AddInModelSearch)
- Example LINQ to XML (Show all your EA searches in the EA Model Search Window
- [LINQPad Command Interface](http://www.linqpad.net/lprun.aspx): Example how to run a LINPad query from your AddIn via the [LINQPad Command Interface](http://www.linqpad.net/lprun.aspx)
- [EaBasicQuery.linq](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/AddInSimple): Example LINQPad query to get the Requirement types from EAExample.eap into HTML, csv and text
- See how to distribute your Add-In with the WIX Toolset.
- [Useful functions to axcelerate your Add-Ins development](LinqToSql#useful-hotools-functions)

AddiÍnSimple is based on [Geert Bellekens Tutorial Your First AddIn in 10 Minutes](https://bellekens.com/2011/01/29/tutorial-create-your-first-c-enterprise-architect-addin-in-10-minutes/)

![Shape Script](images/ShapeScript.png)
![AddInSimple LINQ to SQL into EA Search Windows](images/AddInSimpleLinqToSql.png)
![AddinSimple LINQPad to HTML](images/LinqToSqlExample4.png)
![](images/LINQPadExample1.png)

#### LINQPad

AddInSimple show you the following LINQPad features:

- DemoRunLinqPadQueryToHtmlCsvText
  - Run [LinqPad query](LinqPad) with output HTLM (Requirement Types)
  - Reads the first table of HTML and output this in EA Model Search Window
  - Show HTML
  - Run [LinqPad query](LinqPad) with output csv
  - Show csv with your default csv application (usually Excel)
  - Run [LinqPad query](LinqPad) with output text
  - Show text with your default csv application (usually Excel)
- DemoRunLinqPadAndShowEaContextInformation
  - LinqPad.GetArg(repository, mySearchString); collects EA context information
  - Run [LinqPad](linqPad) and pass EA context to LinqPad query
  - Query may use the information
  - Output the results in EA Model Window 
 
See also: [Useful hoTools function](LinqToSql#useful-hotools-functions)

### Implementation

You find it as part of open source software hoTools.

![AddinSimple on GITHUB](images/AddInSimpleGITHub.png)
![AddinSimple on GITHUB](images/DependenciesGraph.png)


See:
- [AddinSimple on GITHUB](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools)
- [Add-In](AddIn)




### References

- [AddInSimple: C# Example Addin with Shape Script extension](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/AddInSimple)
- [AddinSimpleSetup: C#/WIX Example Installation Project for AddinSimple](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/AddInSimpleSetup)
- [Tip&Tricks](tips&tricks)
- [SPARX Tricks and Traps Add-In Deployment](http://sparxsystems.com/enterprise_architect_user_guide/13.5/automation/tricksandtraps.html)
- [EA Installation Inspector V2, by Adrian](https://exploringea.com/2015/11/18/ea-installation-inspectorv2/)
- [Non-admin installation of Add-Ins, by Adrian](https://exploringea.com/2016/05/26/non-admin-installation-of-addins/)
- [Tutorial: C# Add-In in 10 minutes, by Geert Bellekens](https://bellekens.com/2011/01/29/tutorial-create-your-first-c-enterprise-architect-addin-in-10-minutes/)
- [Implementation](Implementation#Structure)
- [Installation](Installation)

#### Books

- [Fifty Enterprise Architect tricks, by Peter Doomen](https://leanpub.com/entarch)
- [Scripting Enterprise Architect, by Thomas Kilian](https://leanpub.com/ScriptingEA)
- [Inside Enterprise Architect, by Thomas Kilian](https://leanpub.com/InsideEA)
- [Shape Script made easy, by Thomas Kilian](https://leanpub.com/shapescript)
- [Domain Specific Profiles, by Thomas Kilian](https://leanpub.com/EA-MDG-Profiles)

