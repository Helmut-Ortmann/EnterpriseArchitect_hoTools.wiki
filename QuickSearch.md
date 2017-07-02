## Quick Search

With 'Quick Search' you have EA Searches and hoTools [SQL](SQL) Searches at your finger tip:


- [Quick Search](#quick-search) with default Search Name
- [Autocomplete](#autocomplete)Type the Search Name (Autocomplete)
- [Fuzzy Find Search](#find-search) by typing a part of the Search Name with Blank to see all matching Searches
- [Just type Blank](#find-search) to see all Searches. 

The results you see in the EA Model Search Window, as usual.
### Quick Search Field
- Press Enter to run the default or entered Search


![](images/QuickSearch.png)

At run time you may change the:
- EA Search name
- [SQL](SQL) Query file name ('mySql.sql') which is in the defined path (see: [Settings SQL ](SettingsSqlAndScript) )
  - mySearch.sql (see SQL Paths)
  - c:\..\..\mySearch.sql (absolute path)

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