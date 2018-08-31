# Standard Searches

There are a lot of Searches in EA. The Standard EA Searches and your EA-Searches, [SQL Searches](SQL). 

Here you read how to get your most valuable searches inventoried, and access them easily. You can access all available searches without explicitly catalogue them. It's just easier to find them.


## Inventory

hoTools inventories:
- All *.sql searches defined in [path](SettingsSqlAndScript#sql-path)
- All MDG searches
- EA standard searches defined in 
  - EaStandardSearches.json (c:\Users\\&LT;user>\AppData\Local\Apps\ho\hoTools\\)
- Individuel searches defined in
  - UserSearches.json (c:\Users\\&LT;user>\AppData\Roaming\ho\hoTools\\)

## EA Standard Searches

In EaStandardSearches.json (c:\Users\\&LT;user>\AppData\Local\Apps\ho\hoTools\\) you find all the SPARX EA standard searches. If something is missing or you like to edit the file.


- [Installation](Installation.md).

## User Searches

In UserSearches.json (c:\Users\\&LT;user>\AppData\Roaming\ho\hoTools\\) you define your most valuable Searches.

An entry looks:

````
/* Category: my */
    {
        "Name": "xx1",
        "Description": "My Search Specification for xx1",
        "Category": "my",
        "Favorite": "true",
        "EARelease": "9,10,11,12,12.1,13,13.5,14"
    },
````


- [Installation](Installation.md).

### Inventory of Searches

hoTools makes during startup an inventory of available [Searches](EaSearches) and [Scripts](Scripts). 

It searches for:

- EA User Searches
- MDGs
- In SQL Path for *.sql files with [SQL Scripts](SQL) 


### LinqPad Path

With the hoTools GUI, you can also execute [LINQPad queries](LinqToSql).

### SQL Path

You find the SQL Path in [Settings SQL and Scripts](SettingsSqlAndScript). It specifies in a semicolon separated list the directories hoTools searches for SQL Scripts (*.sql files). 

![](images/SettingsSearch.png)

#### Update Inventory

If you have added new Searches or Scripts make:

- File, Update Searches and Scripts


### References

- [Autocomplete find Search](Autocomplete)
- [Edit SQL Search](SqlExternalEdit)
- [Execute Search](ExecuteSearch)
- [Export SQL results to Excel](Export)
- [Export csv from Clipboard to Excel](Export)
- [Find Search](FindSearch)
- [Fuzzy find Search](FindSearch#find-search)
- [LinqPad](LinqToSql)
- [MdgBasic: Basic Searches and more](MdgBasic)
- [MdgCompilation: Advanced Searches and more](MdgCompilation)
- [Quick Search](QuickSearch)
- [Settings SQL](SettingsSqlAndScript)
- [SQL Search](SQL)
- [Standard Searches](StandardSearches)
- [Toolbar](Toolbar)


