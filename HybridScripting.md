## Hybrid Scripting

Use C#, Java from your EA Context Menu:

![Call C#, Java from Context](images/HybridScriptingCallFromContext.png)

You want to integrate C#, Java, or so. With VBScript, JScript or JavaScript EA Integration is easy and well known. Use the Script in a Context Menu of Browser, Diagram, Search-Results. But how to do it with C# or Java? Use the power of Script Integration together with state of the art languages - or simply languages you like most.

It's simple: Just call your C# or Java from within your favorite EA Scripting language. Make the EA integration as you are familiar with and then call C# or Java to make the heavy work. In essence, the sripting language is a small wrapper for Integration.

**This works for all EA Versions, without Administration rights to install**

With Version 13 EA adds C# and Java support into their developing environment. You can use it, you can look at it how it works, or you make your work with your beloved environment. Sparx names it Hybrid Scripting. hoTools provides the VB Script 'RunCommand' to easily run your C# or Java Console Program from the powerful EA Script Environment.

The things you have to learn are:

- How do I call C# or Java from VBScript, JScript or JavaScript
- How do I connect C# or Java to the right EA Repository
- How do I pass parameters and get the result

You are not confined to C# or Java. If your language support Microsoft COM you can use the here described principles.

### EA Environment

SPARX delivers two files:

**C#:**

- Interop.EA.dll
- SparxSystems.Repository.dll

**Java:**

- eaapi.jar
- SSJavaCOM.dll

 to use the EA API efficiently. With these files, you can use the EA Hybrid development environment as well as any other IDE you like most. In other words: You can use the power of state of the art languages to perform your scripting. Integrating Scripting in EA is as easy as you know it from the well known Scripting Languages

- VB Script
- JavaScript
- JScript.
 
This **without** installing anything or needing Admin rights. 

### How to use it

[RunCommand.vbs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/HybridScriptingExe/vb) contains two wrapper

- RunCommand() for Java
- RunCommandJava() for C#
 
to call your script written in a language supported by SPARX (C#, Java,..). Just one or two lines of code in VB Script. 

**C#**

    ' Run ping.exe, pass the parameters ProcessID, par1, par2 and return Standard Output
    result = RunCommand("ping", "par1 ", "par2")


**Java**

    ' Run in folder SparxSystems the class RepositoryInterface and pass the parameters
    ' ProcessID, par1, par2 and 
    ' return Standard Output
    result = RunCommandJava("c:\temp\java", "SparxSystems.RepositoryInterface", "par1", "par2")
    
Remarks:
- SparxSystems is the folder in which the *.java file is located
- RepositoryInterface is the class to use, the main function is called



### Under the hood

Have a look on the two SPARX Resources:

- [SPARX Webinar Hybrid Scripting](http://www.sparxsystems.com/resources/webinar/release/ea13/videos/hybrid-scripting.html)
- [SPARX Tutorial Hybrid Scripting](http://www.sparxsystems.com/resources/user-guides/automation/hybrid-scripting.pdf)

| Name               | Description |
| ------------------ | ----------- |
| [RunCommand.vbs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/HybridScripting/vb/RunCommand.vbs)     | VB Script Wrapper to call your *.exe written in an EA supported language (e.g. C#, Java)|
| [RunCommandTest.vbs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/HybridScripting/vb/RunCommandTest.vbs) | VB Script Test to show how it works |

### Configure

Critical for success is to easyly find the files to execute. Some possible solutions are:

**C#**

- Use the Windows Environment variable %PATH% to find the *.exe files you want to use for Hybrid Scripting.
- EA Local path ID

**Java**

- Make sure the 'java' is find. E.g. use the Windows Environment variable %PATH% to find java.
- Make sure that EA finds javac (compiler) during the build.


### Examples

| Short      | Technology | Description                                   | pro                                     | cons                     |
| -----------| ---------- | --------------------------------------------- | --------------------------------------  | ------------             |
| Connect EA | C# Class   | Example how to connect to EA Instance by the passed EA process id using the windows ROT (Running Object Table). See [['HybridScriptingConnectEA'|https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/HybridScriptingConnectEA]] in hoTools. | Understand, customize to your needs | Use the off the shelf EA 'SparxSystems.Repository.dll'|
| C# Sparx   | *.exe      | SPARX Environment, no admin rights required   | easy, out of the box, no rights         | only basic types         |
| Java Sparx | *.jar      | SPARX Environment, no admin rights required   | easy, out of the box, no rights         | only basic types         |
| C# VS2017  | *.dll      | VS2017, admin rights required to register dll, [[see HybridScriptingDll|https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/HybridScriptingDll]] | IDE, full Script integration, all types | registration, admin right|
| C# VS2017  | *.exe      | VS2017, no admin rights required, [[see HybridScriptingExe|https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/HybridScriptingExe]]              | IDE, no rights                          | only basic types         |

Best integration offers implementing C# Scripting as an EA Addin. But it's more effort and needs Administration rights for installation.

Of course, there are other possible good solutions!


### References

- [SPARX Community: Hybrid Scripting with C# for VB Script](http://community.sparxsystems.com/community-resources/1065-use-c-java-for-your-vb-script)
- [SPARX Webinar Hybrid Scripting](http://www.sparxsystems.com/resources/webinar/release/ea13/videos/hybrid-scripting.html)
- [SPARX Tutorial Hybrid Scripting](http://www.sparxsystems.com/resources/user-guides/automation/hybrid-scripting.pdf)
- [RunCommand.vbs, the wrapper to call C#/Java](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/HybridScriptingExe/vb)
- [HybridScripting for *.exe (C#, vbscript JAVA+C#)](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/HybridScriptingExe)
- [HybridScripting for *.dll (C#)](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/HybridScriptingDll)


#### Books

- [Fifty Enterprise Architect tricks, by Peter Doomen](https://leanpub.com/entarch)
- [Scripting Enterprise Architect, by Thomas Kilian](https://leanpub.com/ScriptingEA)
- [Inside Enterprise Architect, by Thomas Kilian](https://leanpub.com/InsideEA)
- [Shape Script made easy, by Thomas Kilian](https://leanpub.com/shapescript)
- [Domain Specific Profiles, by Thomas Kilian](https://leanpub.com/EA-MDG-Profiles)
