# MDG: hoToolsHybridScripts

Use the power of Java, C# inside your EA VBScripts, JScripts, JavaScripts. Write a Console Application with Java, C# and call them. SPARX calls this [HybridScripting](HybridScripting).

![](images/HybridScriptCall.png)


## Integration

Use Windows Environment Variable 'Path' to avoid using absolute paths.

## Examples

* [C# Script & vbscript launcher](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/HybridScriptingExe)
* [C# Script advanced](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/HybridScriptingAdvanced)

### C#

```vbscript
' Test Run C#(..,..)
result = RunCommand("myC#Script.exe", "", " ")
```

### Java

```vbscript
' Test RunJava(..,..)
result = RunCommandJava("java.exe", "SparxSystems.RepositoryInterface", " ", " ")
```

### Reference

* Code
  * [C# Script & vbscript launcher](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/HybridScriptingExe)
  * [C# Script advanced](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/HybridScriptingAdvanced)
* [EA MDG](https://sparxsystems.com/enterprise_architect_user_guide/14.0/modeling_tools/manage_mdg_technologies.html)
* [Hybrid Scripting](HybridScripting), call Java, C# from your EA VBScript, JScript, JavaScript
* [Installation](Installation)
* [MDG](MDG)
  * [hoMdgBasic](MdgBasic)
  * [hoMdgCompilation](MdgCompilation)
  * [hoMdgHybridScripting](MdgHybridScripting)
  * [hoModelView](hoModelViewMDG)
