![hoTools compact](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/OverviewHoTools.png)

## Why hoTools?

I like when things run smoothly and easyly, without searching or thinking a lot. An [EA SQL error message](SqlError) with means almost nothing to me was the start. Thinking, searching - ah remember, there was something, a file were I can get this message - just....

**That bothers me.**

Another story:
Good modeling is like feeling as an author who explains the topic at hand to his audience, the reader of the model. Therefore making easy to read diagrams with a lot of annotations and just good looking is a challenge. That was the birth of [LineStyle](LineStyle) and the annotation features [Add Note/Constraint/NoteFeature](AddNoteOrConstraint).

After learning and get experienced with C# I was frustrated with the Scripting Languages VB & co. Writing, testing, changing,.. With C# I experienced a lot of tools and most of the errors the compiler found and not I or my customers during using it. After EA released Version 13 with [Hybrid Scripting](HybridScripting) I developed a little [Wrapper](HybridScripting) to call C#, Java,.. from VB Script.

It's easy, being frustrated and finding a solution which will enjoy me often. That was the first step to hoTools, a remedy against bothering, searching, pressing a lot of keys and more.

**Besides, I enjoy to automate and make things run smoothly.**

## What is hoTools?

hoTools is a graphical EA Addin to make work with EA easier. Many functions are tuned to perform everyday work with one mouse click.

**Too complicated to start? Probably, configure the appearance according to your needs. [See Settings.](SettingsGeneral)**

![hoTools compact](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/OverviewHoTools.png)
![Find and Replace](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/OverviewFind.png)
![hoTools full](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/hoToolsFull.png)

![hoSQL](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/OverviewSQL.png)
![hoScript](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/images/OverviewScript.png)

The main features are:

- [hoTools](hoTools) Assortment of one click Tools ([set LineStyle](LineStyle), [show Port](Port), [Quick Search](QuickSearch), [Diagram Styles](DiagramGeneralStyles),)
- [Find and Replace](FindAndReplace)
- [SQL](SQL)  SQL Workbench with advanced features 
  - [Macros](EaSqlMacro) like #TreeSelectedGUIDS#
  - [Templates](EaSqlTemplates) like insert 'SQL Branch Template'
- [Scripts](Scripts)  Run a Script on SQL results
- [LINQPad support](LinqPad)
- [Hybrid Scripting](HybridScripting)
- [Add-In support, ShapScript & more](addin)
- [Overview](Overview)  Overview with all features

## Installation

- [Installation](Installation)
- [WIX installer to install without admin privileges](AddinWithoutAdmin)
- [x64 AddIn](x64)

## Implementation

- [Implementation](Implementation)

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

- [Add-In Development](AddIn)
- [Tips&Tricks](Tips&Tricks)
- [hoTools](hoTools)
  - [Global Keys](GlobalKeys)
  - [Toolbar](Toolbar)
  - [Linestyle](Linestyle)
  - [Find and execute Search](FindSearch)
  - [Set Diagram Style](DiagramGeneralStyles) / [Diagram completeness marker](DiagramNodeIncompleteLinks)
  - [Auto Generate Name/Alias](AutoNumber)
  - [Update Hyperlinks in Notes](UpdateHyperlinksInNotes)
  - [Port](Port)
- [LINQ to SQL](LinqToSql), Powerful!
- [SQL](SQL)
- [Scripts](Scripts)
- [Implementation](Implementation)
- [Installation](Installation)
- [Add-In support, ShapScript & more](addin)
- [Hybrid Scripting](HybridScripting)
- Import and Export
  - [Export SQL results to Excel](Export#sql-to-excel)
  - [Export EA *.csv from Clipboard to Excel](Export#clipboard-to-excel)
  - [Update Glossary from *.csv](Import)
- Settings
  - [General](SettingsGeneral)
  - [LineStyle](Settings_Default_Linestyle)
  - [Toolbar](SettingsForToolbarsAndServices)
  - [Global Keys](Settings-Global-Keys)
  - [SQL + Script ](SettingsSqlAndScript)
- Advanced
  - [LINQPad, Interactive test your Code Snippet, LINQ to SQL](LINQPad), the powerful alternative to SQL (write once use everywhere)
  - [LINQ to SQL](LinqToSql), the powerful alternative to SQL for your [Add-In](AddIn) (write once use everywhere)
  - [AddInSimple the show case to develop yout Add-In](AddinSimple)
  - [Hybrid Scripting](HybridScripting)
- Insides
  - [Installation](Installation)
  - [x64](x64)
  - [Implementation](Implementation)  
