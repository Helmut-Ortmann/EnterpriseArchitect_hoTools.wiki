## Settings General

Define what you see of:

![](images/hoToolsFull.png)

Here you define (see also Tooltips):

- Show Addins
  - [hoTools](hoTools) (Line style and more)
  - [Find&Replace](FindAndReplace) 
  - As
    - Addin Tab in the Addin Window
    - Own EA Window (Tab Window, free, dockable,..)  
- [Global Keys](GlobalKeys)
  - Shortkey Support
- [Toolbar](Toolbar) 
  - Show Service Button
  - Show Search Button 
- [Favorite](Favorite) Buttons
- Visualize [Linestyle](FindUsage) Buttons
- Visualize [Conveyed Items](ConveyedItems) support
- VC (Version Control) + SVN is mostly implemented in [Menu VC](VcAndSvn)

### First Addin Tab
The EA Addin Windows supports Tabs for Addins which have a caption. You can choose which Tab you want to be activated first.

### Quick Search

Define the Search name for [Quick Search](QuickSearch):
- EA [Searches](EaSearches) Name
- [SQL](SQL) file name (see SQL Paths)
- absolute SQL file like c:\..\..\mySearch.sql

### SQL Paths

Define the paths hoTools shall search for SQL. It is a semicolon separated list. You can always use the complete paths.


### LINQPad

[LINQPad](LinqPad) is an interactive Scratchpad for SQL, C#, VB, F#. It's not part of hoTools!

To run complex SQL queries from EA just like other queries hoTools has this LinqPad interface:

- LINQPadSupport
- LINQPad path
  - A semicolon separated list of folders hoTools can find your [LINQPad](LinqPad) query files (*.LINQ)
- LPRun.exe path (in LINQPad installation folder)
- Temp folder


### Load MDG during startup

You may load the hoTools example MDGs
- [hoToolsBasic.xml](MdgBasic)
- [MdgCompilation.xml](MdgCompilation) 

### Auto Counter

You may use [Auto Counter](AutoNumber) for ObjectTypes and their Stereotype:
- Generate Name or Alias when creating the specified ObjectType/Stereotype
- Genearate Name or Alias for all elements according to ObjectType/Stereotype
- Define rules in Settings.json


### General Setting Dialog

![](images/SettingsGeneral.png)



### hoTools with all possible features
Remember, you can define what you see!

![](images/hoToolsFull.png)    ![](http://i.imgur.com/lM2XJs4.png)

## References

- [Add-In simple](AddInSimple), supports [LinqToSql](LinqToSql)
- [LINQPad](LinqPad)
- [Auto Generate Name/Alias](AutoNumber) 
- [Composite switch](Composite)
- [Conveyed items](ConveyedItems)
- [Display Behavior](DisplayBehavior)
- [Favorites](Favorite)
- [Find uasage](FindUsage)
- [Line Style](LineStyle)  
- [Locate Operation](LocateOperation)
- [Locate Type](LocateType)
- [Port](Port)
  - [Port synchronization](PortSynchronization)
- [Quick Search](QuickSearch)
- [Reverse direction of diagram link](Port)
- [Update Parameter](UpdateParameter)         