## Add-In: Shape Script

![](images/ShapeScript.png)

You need something you can't express with [EA ShapeScript](http://www.sparxsystems.com/enterprise_architect_user_guide/10/extending_uml_models/shape_editor_2.html) language. Add-Ins give you the power to almost visualize everything. The things you have to consider:

- First Add-In for ShapeScript needs some time
- Diagram rendering performance may be decreased 

### Steps


1. Specify what you want to visualize

   print("#ADDIN:AddInSimple, GetParentProperty, TAG=TEST#");
2. Define a Stereotype, [see e.g. Domain specific Profiles, by Thomas Kilian](https://leanpub.com/EA-MDG-Profiles)
3. Write your ShapeScript, [see e.g. Shape Script made easy, by Thomas Kilian](https://leanpub.com/shapescript)
4. Develop your Add-In (usually, add a public function to an existing one)

   public string GetParentProperty(EA.Repository repository, string eaGuid, object theParams) {..}
5. Install Add-In (you can test it in DEBUG mode first)
6. Test, improve and give feedback

### Example

hoTools contains two C# Visual Studio 2017 projects which show:

- How to construct an Addin, [see AddInSimple](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/AddInSimple)
- How to deploy an Addin using a WIX Installation Project, [see, AddInSimpleSetup](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/AddInSimpleSetup) 
- Two Example Shape Script methods:
  -  public string GetValueForShape(EA.Repository repository, string eaGuid, object theParams)
  -  public string GetParentProperty(EA.Repository repository, string eaGuid, object theParams)

#### GetParentProperty

The Shape Script print method GetParentProperty outputs the specified information of a parent Element. GetParentProperty supports the following theParams values (see implementation):

- ALIAS
- COMPLEXITY
- ISSUE=&lt;IssueName> (visualize Reporter)
- KEYWORDS
- LANGUAGE
- NAME
- PHASE
- RESOURCE=&lt;ResourceName> (Visualize Role)
- RISK=&lt;RiskName>   (visualize weight)
- RUNSTATE
- STATUS
- STEREOTYPE
- TAG=&lt;TagName>
- TEST=&lt;TestName> (visualize test result)
- TYPE
- VERSION

#### More

If you understand how to implement & deploy an Add-In, then it's just a few lines of code. The example should give you the know-how to do it or to find someone who will make it for you.
        

### Cons

To install Add-Ins the user needs local administration rights. You may look to [Non-admin installation of Add-Ins](https://exploringea.com/2016/05/26/non-admin-installation-of-addins/) to find a way around.

Be aware: Excessive use of Add-In to print in Shape Scripts may decrease diagram rendering performance. 



#### Books

I've found, bought, and appreciated the following books 

- [Fifty Enterprise Architect tricks, by Peter Doomen](https://leanpub.com/entarch)
- [Scripting Enterprise Architect, by Thomas Kilian](https://leanpub.com/ScriptingEA)
- [Inside Enterprise Architect, by Thomas Kilian](https://leanpub.com/InsideEA)
- [Shape Script made easy, by Thomas Kilian](https://leanpub.com/shapescript)
- [Domain Specific Profiles](https://leanpub.com/EA-MDG-Profiles)


### References

- [EA Forum entry to show the principles](http://www.sparxsystems.com/cgi-bin/yabb/YaBB.cgi?num=1326759082/1#1)
- [AddInSimple: C# Example Addin with Shape Script extension](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/AddInSimple)
- [AddinSimpleSetup: C#/WIX Example Installation Project for AddinSimple](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/AddInSimpleSetup)
- [Tip&Tricks](tips&tricks)
- [SPARX Tricks and Traps Add-In Deployment](http://sparxsystems.com/enterprise_architect_user_guide/13.5/automation/tricksandtraps.html)
- [EA Installation Inspector V2, by Adrian](https://exploringea.com/2015/11/18/ea-installation-inspectorv2/)
- [Non-admin installation of Add-Ins](https://exploringea.com/2016/05/26/non-admin-installation-of-addins/)
- [Tutorial: C# Add-In in 10 minutes, by Geert Bellekens](https://bellekens.com/2011/01/29/tutorial-create-your-first-c-enterprise-architect-addin-in-10-minutes/)
- [Implementation](Implementation#Structure)


#### Books

- [Fifty Enterprise Architect tricks, by Peter Doomen](https://leanpub.com/entarch)
- [Scripting Enterprise Architect, by Thomas Kilian](https://leanpub.com/ScriptingEA)
- [Inside Enterprise Architect, by Thomas Kilian](https://leanpub.com/InsideEA)
- [Shape Script made easy, by Thomas Kilian](https://leanpub.com/shapescript)
- [Domain Specific Profiles, by Thomas Kilian](https://leanpub.com/EA-MDG-Profiles)


