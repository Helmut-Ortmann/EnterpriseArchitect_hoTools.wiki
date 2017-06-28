## Why hoTools?

I like when things run smoothly and easyly, without searching or thinking a lot. An [EA SQL error message](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SqlError) with means almost nothing to me was the start. Thinking, searching - ah remember, there was something, a file were I can get this message - just....

**That bothers me.**

Another story:
Good modeling is like feeling as an author who explains the topic at hand to his audience, the reader of the model. Therefore making easy to read diagrams with a lot of annotations and just good looking is a challenge. That was the birth of [LineStyle](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/LineStyle) and the annotation features [Add Note/Constraint/NoteFeature](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/AddNoteOrConstraint).

After learning and get experienced with C# I was frustrated with the Scripting Languages VB & co. Writing, testing, changing,.. With C# I experienced a lot of tools and most of the errors the compiler found and not I or my customers during using it. After EA released Version 13 with [Hybrid Scripting](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/HybridScripting) I developed a little [Wrapper](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/HybridScripting) to call C#, Java,.. from VB Script.

It's easy, being frustrated and finding a solution which will enjoy me often. That was the first step to hoTools, a remedy against bothering, searching, pressing a lot of keys and more.

**Besides, I enjoy to automate and make things run smoothly.**


## What is hoTools?

hoTools is a graphical EA Addin to make work with EA easier. Many functions are tuned to perform everyday work with one mouse click.

**Too complicated to start? Probably, configure the appearance according to your needs. [See Settings.](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsGeneral)**

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/OverviewHoTools.png)![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/OverviewFind.png)
![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/hoToolsFull.png)

![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/OverviewSQL.png)![](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/OverviewScript.png)

The main features are:

- [hoTools](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/hoTools) Assortment of one click Tools ([set LineStyle](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/LineStyle), [show Port](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Port), [Quick Search](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/QuickSearch), [Diagram Styles](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/DiagramGeneralStyles),)
- [Find and Replace](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/FindAndReplace)
- [SQL](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SQL)  SQL Workbench with advanced features (
  - [Macros](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/EaSqlMacro) like #TreeSelectedGUIDS#
  - [Templates](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/EaSqlTemplates) like insert 'SQL Branch Template'
- [Scripts](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Scripts)  Run a Script on SQL results
- [Hybrid Scripting](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/HybridScripting)
- [Overview](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Overview)  Overview with all features



## Installation

- [Installation](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Installation)

## Implementation

- [Implementation](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Implementation)

## Thanks a lot
Thanks a lot to [Geert Bellekens](https://bellekens.com). I've got a lot of ideas and code from his great:


- Navigator
- EA-Matic
- VBScript Library
- Shapescript Library

Thanks a lot to Thomas Kilian, his great e-books about EA and his countless contributions to the EA Forum:
- Inside EA
- ScriptingEA
- Shapescript
- EA-MDG Profiles
- ..

Thanks a lot to Adrian Lincoln with his [EA Installation Inspector](http://community.sparxsystems.com/community-resources/772-ea-installation-inspecto). EA Installation Inspector helped me finding Add-Ins registration errors.

Thanks a lot for the great packages which make work a lot easier:

- KBCsc, handle CSV
- ClosedXML, Excel export without Excel
- DocumentFormat.OpenXml, makes Excel export working
- JSON.NET
- WIX Toolset for installtion
- DuoVia.FuzzyStrings, FUZZY search
- and more

Thanks for the great websites from which I got ideas, snippets and more. Nameless but not forgotten.

Sorry to all I benefited from but wasn't able to mention.


Have a look. It's worth the effort!

## References

- [hoTools](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/hoTools)
  - [Global Keys](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/GlobalKeys)
  - [Toolbar](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Toolbar)
  - [Linestyle](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Linestyle)
  - [Find and execute Search](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/FindSearch)
  - [Set Diagram Style](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/DiagramGeneralStyles) / [Diagram completeness marker](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/DiagramNodeIncompleteLinks)
  - [Auto Generate Name/Alias](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/AutoNumber)
- [SQL](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SQL)
- [Scripts](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Scripts)
- [Implementation](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Implementation)
- [Installation](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Installation)
- [Hybrid Scripting](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/HybridScripting)
- Settings
  * [General](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsGeneral)
  * [LineStyle](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Settings_Default_Linestyle)
  * [Toolbar](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsForToolbarsAndServices)
  * [Global Keys](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Settings-Global-Keys)
  * [SQL + Script ](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/SettingsSqlAndScript)  -
