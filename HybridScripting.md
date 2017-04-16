## Hybrid Scripting

EA Version 13 supports developing in C# and Java with full EA API support. They name it Hybrid Scripting. hoTools provides the VB Script 'RunCommand' to easily run your C# or Java Console Program from the powerful EA Script Environment.

SPARX delivers two DLLs:

- Interop.EA.dll
- SparxSystems.Repository.dll

 to use the EA API efficiently. With these DLLs, you can use the EA Hybrid development environment as well as any other IDE you like most. In other words: You can use the power of state of the art languages to perform your scripting. Integrating Scripting in EA is as easy as you know it from the well known Scripting Languages

- VB Script
- JavaScript
- JScript.
 
This without installing anything or needing Admin rights. 

### How to use it

[RunCommand.vbs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/HybridScripting/vb/RunCommand.vbs) is a little wrapper to call your script written in a language supported by SPARX (C#, Java,..). Just one or two lines of code in VB Script. 

### Under the hood

Have a look on the two SPARX Resources:

- [SPARX Webinar Hybrid Scripting](http://www.sparxsystems.com/resources/webinar/release/ea13/videos/hybrid-scripting.html)
- [SPARX Tutorial Hybrid Scripting](http://www.sparxsystems.com/resources/user-guides/automation/hybrid-scripting.pdf)

| Name               | Description |
| ------------------ | ----------- |
| [RunCommand.vbs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/HybridScripting/vb/RunCommand.vbs)     | VB Script Wrapper to call your *.exe written in an EA supported language (e.g. C#, Java)|
| [RunCommandTest.vbs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/HybridScripting/vb/RunCommandTest.vbs) | VB Script Test to show how it works |

### Configure

Use the Windows Environment variable %PATH% to find the *.exe files you want to use for Hybrid Scripting.

Possibilities:

- Windows Environment Variable %PATH%
- Other Environment Variable
- EA Local Path ID
- your ideas




## References

- [SPARX Webinar Hybrid Scripting](http://www.sparxsystems.com/resources/webinar/release/ea13/videos/hybrid-scripting.html)
- [SPARX Tutorial Hybrid Scripting](http://www.sparxsystems.com/resources/user-guides/automation/hybrid-scripting.pdf)
- [RunCommand.vbs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/HybridScripting/vb/RunCommand.vbs)
- [RunCommandTest.vbs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/HybridScripting/vb/RunCommandTest.vbs)
