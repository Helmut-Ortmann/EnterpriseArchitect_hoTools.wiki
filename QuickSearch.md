## Quick Search

A hoTools standard Search for every day work. You can access the predifined Quick Search by:


- [Toolbar](#run-searches-example), define a Button as Quick Search
- Just type Quick Search
- Change the default Quick Seaerch by [Toolbar Settings](Toolbar).

![](images/ToolbarSearch1.png)

- [Toolbar](#run-searches-example), define a Button as Quick Search
- [Quick Search](#quick-search) with default Search Name defined in [Configuration](#configure) 
- [Autocomplete](#autocomplete)Type the Search Name (Autocomplete)
- [Fuzzy Find Search](#find-search) by typing a part of the Search Name with Blank to see all matching Searches
- [Just type Blank](#find-search) to see all Searches (EA, [SQL](SQL), [LINQPad](LinqPad)). 

The results you see in the EA Model Search Window, as usual.

Tips:

- Double Left Click in <Search Term>: Copies the Clipboard and runs the search.
- [MdgBasic: Basic Searches and more](MdgBasic)
- [MdgCompilation: Advanced Searches and more](MdgCompilation)

### Quick Search Field

- Press Enter to run the default or entered Search
- Double Left Click in <Search Term>: Copies the Clipboard and runs the search.


![](images/QuickSearch.png)

At run time you may change the:

- EA Search name
- [SQL](SQL) Query file name ('mySql.sql') which is in the defined path (see: [Settings SQL ](SettingsSqlAndScript) )
  - mySearch.sql (see SQL Paths)
  - c:\..\..\mySearch.sql (absolute path)
- [LINQPad](LinqPad) Query file (*.LINQ), LINQPad isn't part of hoTools

### Boost your Reviews

Locate the GUID [Service](Services) on a Button. Click on the Button and insert the GUID in your review document by simple CTRL +V (Insert).

To find the location in EA use the hoTools [Search](ExecuteSearch) 'Quick Search'. Insert the GUID from Clipboard copy it into the <Search Term>. E.g. Double Left Click does the job and shows the wanted element.

Note: You find 'Quick Search' in [MdgBasic](MdgBasic) shipped with hoTools. 

![Review with GUID](images/Review.png)
### Search Term
- Search Term (here: 'mySearchTerm') you want to search for
  - '*','%','#WC#' as arbitrary characters (see [Wild cards](WildCards))
  - '_','?' as one single character 



### Autocomplete

Type the starting characters of your search. Autocomplete shows you the search.

![](images/QuickSearchAutocomplete.png)

### Find Search 

Type Blank in the Empty "Quick Search" field and get all available Searches.

Type some characters and then Blank. hoTools find matching searches. See:

![](images/QuickSearchFind.png)


### Inventory of Searches

hoTools makes during start up an inventory of available Searches and Scripts. 


#### Default EA Searches

The default EA-Searches are shipped with hoTools together with the dll in:
- users\<userName>AppData\Local\Apps\hoTools\
-- EaStandardSearches.json

See also:
- [Installation](Installation.md).

#### Update Inventory

If you have added new Searches or Scripts make:

- File, Update Searches and Scripts


### Configure

You can define a default 'Search Name' for a Quick Search. You may overwrite the Search Name or *.sql file at run time. See:


- [Autocomplete](#autocomplete) or 
- [Find Search](#find-search)
 

[General Settings](SettingsGeneral)

![](images/QuickSearchExample.png)

## References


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
