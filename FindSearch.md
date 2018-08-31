# Find and execute Search

Find your Search among the many you want to deal with. Easy, in one place:

- [EA Searches](http://www.sparxsystems.com/enterprise_architect_user_guide/14.0/model_navigation/pre-defined_search_definitions.html)
- [SQL Searches, *.sql](SQL)
- [LinqPad Searches (hoTools + LinqPad)](LinqToSql)

## Autocomplete
![](images/AutoCompleteExample.png)
## Find by
![](images/FindSearches.png)

## Inventory

hotools inventories searches:
- All *.sql searches defined in [path](SettingsSqlAndScript#sql-path)
- All MDG searches
- [EA standard searches](StandardSearches) defined in 
  - EaStandardSearches.json (c:\Users\\&LT;user>\AppData\Local\Apps\ho\hoTools\\)
- [My standard searches](StandardSearches) defined in
  - UserSearches.json (c:\Users\\&LT;user>\AppData\Roaming\ho\hoTools\\)

## GUI
![](images/ToolbarSearch1.png)

To find and execute your Search you type in the &lt;Search Name> field:

- [Autocomplete](#autocomplete) Type the Search Name (Autocomplete)
- [Fuzzy Find Search](#find-search) by typing a part of the Search Name with Blank to see all matching Searches
- [Just type Tabulator, ALT, Cursor up/down, Blank](#find-search) to see matching Searches. 

Another approach is to organise Searches as MDG. The benefits are:

- EA catagorises Searches according to MDG name
- You can quickly switch on/off MDGs / technologies

### Execute Search


- [Execute the Search](ExecuteSearch) with "Enter"
  - Enter &lt;Search Name>, &lt;Search Term> as you know from EA 
     - hoTools consider the following Searches:
          - [EA Searches](http://www.sparxsystems.com/enterprise_architect_user_guide/13.5/model_navigation/search_view.html)
          - [SQL Searches, *.sql](EASearches)
             - *.sql according to [SQL Path](#sql-path)  
          - [LinqPad Searches (hoTools + LinqPad)](LinqToSql)

        - All EA Searches
        - SQL Search Scripts (*.sql) according to [SQL Path](#sql-path) 

The results you see in the EA Model Search Window, as usual. You can Export the results to [Excel](Excel).




### Autocomplete

Type the starting characters of your search. Autocomplete shows you the search.

![](images/QuickSearchAutocomplete.png)

### Find Search 

Type 'Tab' or 'ALT' or 'Blank' in the Empty "Quick Search" field and get all available Searches.

Type some characters and then 'Tab' or 'ALT' or 'Blank'. hoTools find matching searches. See:

![](images/QuickSearchFind.png)

The supported Fuzzy-Algorithms are:

- [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance)
- [Phrase Similarity](https://www.codeproject.com/Articles/638280/An-algorithm-of-phrases-similarity-calculation-and)

To optimal use the Phrase-Algorithm split the phrases by blank, comma, CamelCase notation.


### Inventory of Searches

hoTools makes during startup an inventory of available Searches and Scripts. It searches for:

- EA User Searches
- MDGs
- SQL Path for *.sql files with SQL Scripts 


### LinqPad Path

With the hoTools GUI, you can also execute [LINQPad queries](LinqToSql).

### SQL Path

You can define the SQL Path in [Settings SQL and Scripts](SettingsSqlAndScript). It specifies in a semicolon separated list the directories hoTools searches for SQL Scripts (*.sql files). 

![](images/SettingsSearch.png)




#### Standard EA Searches

The [Standard EA-Searches](StandardSearches) are shipped with hoTools together with the dlls in:

- users\\&lt;userName>\AppData\Local\Apps\hoTools\
 - EaStandardSearches.json
 - UserSearches.json 
     -  Example to specify user Searches, copy into:
     -  users\\&lt;userName>\Roaming\ho\hoTools\ 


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


