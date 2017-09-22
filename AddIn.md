## Add-Ins

With EA Add-Ins you can make marvelous things. Usually, you need some time to:

- grasp the possibilities
- avoid typical pitfalls
- cope with the nuts and bolts
- handle deployment

### AddInSimple

[AddInSimple](AddInSimple) is part of hoTools and shows basic features to develop your Add-Ins with:

- Structure of a simple Add-In
- Example to use [LINQ to SQL](LinqToSql) to get almost everything from your EA models
- Example to visualize information with [Shape Scripts](addinshapescript) and Add-In extensions
- Example of an [Add-In Search](AddInModelSearch)
- See how to distribute your Add-In with the WIX Toolset.

AddiÍnSimple is based on [Geert Bellekens Tutorial Your First AddIn in 10 Minutes](https://bellekens.com/2011/01/29/tutorial-create-your-first-c-enterprise-architect-addin-in-10-minutes/)

### Application area

- Make your own [Views](home) with user interaction
- Generate and navigate
- Automation
- Give [Shape Scripts](addinshapescript) the extra feature
- Make your arbitrary complex [Model Search](AddInModelSearch) 

![Shape Script](images/ShapeScript.png)
![hoTools compact](images/OverviewHoTools.png)

### Cons

To install Add-Ins the user needs local administration rights. You may look to [Non-admin installation of Add-Ins](https://exploringea.com/2016/05/26/non-admin-installation-of-addins/) to find a way around.

### Tips

I use

- [LINQPad](https://www.linqpad.net/) to test code and make quick queries in EA (C#, F#, VB)
- [LinqToSql](LinqToSql) to develop complex and database independent queries


![Check installation with EA Installation Inspector V4](images/EaInstallationInspectorV2.png)

Visual Studio clean solution often helps!

![Check installation witn EA Installation Inspector V2, error](images/EaInstallationInspectorV2error.png)

In case of installation issues like can't load Add-In:

- If you change an assembly version of a COM object of your Add-In (Root+every Window) you have to update the file information (collect by WIX or simply update the version)
- [EA Installation Inspector](https://community.sparxsystems.com/community-resources/772-ea-installation-inspector)

### Visual Studio

![](images/VsBuild.png)
![](images/VsAssembly.png)
![](images/VsDebug.png)



### References

- [Implementation COM Objects](Implementation#deployment)
- [AddInSimple the show case to develop yout Add-In](AddinSimple)
- [AddInSimple: C# Example Addin with Shape Script extension](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/AddInSimple)
- [AddinSimpleSetup: C#/WIX Example Installation Project for AddinSimple](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/AddInSimpleSetup)
- [Tip&Tricks](tips&tricks)
- [SPARX Tricks and Traps Add-In Deployment](http://sparxsystems.com/enterprise_architect_user_guide/13.5/automation/tricksandtraps.html)
- [EA Installation Inspector V4, by Adrian](https://community.sparxsystems.com/community-resources/772-ea-installation-inspector)
- [Non-admin installation of Add-Ins, by Adrian](https://exploringea.com/2016/05/26/non-admin-installation-of-addins/)
- [Tutorial: C# Add-In in 10 minutes, by Geert Bellekens](https://bellekens.com/2011/01/29/tutorial-create-your-first-c-enterprise-architect-addin-in-10-minutes/)
- [Implementation](Implementation#Structure)
- [Tips & Tricks](tips&tricks)

#### Books

- [Fifty Enterprise Architect tricks, by Peter Doomen](https://leanpub.com/entarch)
- [Scripting Enterprise Architect, by Thomas Kilian](https://leanpub.com/ScriptingEA)
- [Inside Enterprise Architect, by Thomas Kilian](https://leanpub.com/InsideEA)
- [Shape Script made easy, by Thomas Kilian](https://leanpub.com/shapescript)
- [Domain Specific Profiles, by Thomas Kilian](https://leanpub.com/EA-MDG-Profiles)

