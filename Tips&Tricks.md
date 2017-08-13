## Tips & Tricks

Assortments of useful things for every day work with EA.

### Thanks

There are lot more great references and people who share their knowledge. Thanks to all of them.

### Tips

#### Basic

- Review, use GUID to identify an EA item
- Use Glossary

### Advanced

- [LINQ to SQL](LinqToSql), the powerful environment for your Add-In in C#, VB, F# ((Database independent)
- [LINQPad](https://www.linqpad.net/#db) to interactive develop and test your EA query (Database independent)

### Addins

Most EA developer fear it: EA can't find your precious Add-In and gives a meaningless error code. 
My ways are: Use a good example, run it, change it. For me a great help was:

- [Add-In example](AddIn)
- [EA Installation Inspector V2, by Adrian](https://exploringea.com/2015/11/18/ea-installation-inspectorv2/)
- [Non-admin installation of Add-Ins](https://exploringea.com/2016/05/26/non-admin-installation-of-addins/)
- [Tutorial: C# Add-In in 10 minutes, by Geert Bellekens](https://bellekens.com/2011/01/29/tutorial-create-your-first-c-enterprise-architect-addin-in-10-minutes/)

Most errors are simple, and sometimes it looks as if they suddenly (hopefully) disappear.

- Be careful with letter case
- Make Add-In identification explicit with (C#):
  - [ComVisible(true)]
  - [ClassInterface(ClassInterfaceType.None)]
  - [Guid("58E7B70F-16C4-4538-A4E8-AF4EAC27519B")] // replace GUID with a new one
  - [ProgId("AddInSimple.AddInSimpleClass")]
- In Visual Studio ensure that 'Register for COM interop' is checked
- If you use WIX Installer ensure thar the File entry is updated (harvest it and update file entry)

### Debug

If you experience strange error messages during debugging (out of memory,..):

- Select Enable native code debugging

### References

#### Books

- [Fifty Enterprise Architect tricks, by Peter Doomen](https://leanpub.com/entarch)
- [Scripting Enterprise Architect, by Thomas Kilian](https://leanpub.com/ScriptingEA)
- [Inside Enterprise Architect, by Thomas Kilian](https://leanpub.com/InsideEA)
- [Shape Script made easy, by Thomas Kilian](https://leanpub.com/shapescript)
- [Domain Specific Profiles, by Thomas Kilian](https://leanpub.com/EA-MDG-Profiles)

