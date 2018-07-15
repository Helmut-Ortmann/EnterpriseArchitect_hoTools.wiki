## Wildcard 

All SQL queries and &lt;Search Term> supports the following wild cards:

- &#35;WC#  no or arbitrary characters
- '*' or '%' no or arbitrary characters
- '_' or '?' one random character

hoTools translates the DB particular wild card of the current DB (database).

### Examples

- 'myString*' finds everything which starts with 'myString'
- 'myString%' finds everything which starts with 'myString' 
- 'myString#WC#' finds everything which starts with 'myString'    
- 'my_String' finds everything which starts with 'my' followed by one character and by the string 'String' 

## Special Wildcards

The lists isn't complete. If you have some advice contact me and I update it.

### Access

[see: w3schools.com](https://www.w3schools.com/sql/sql_wildcards.asp)

[see: office.com](https://support.office.com/en-gb/article/access-wildcard-character-reference-af00c501-7972-40ee-8889-e18abaad12d1)

-  &#35; Matches any single numeric character
-  [charlist] Defines sets and ranges of characters to match
-  [^charlist] Defines sets and ranges of characters NOT to match
-  [^charlist] Defines sets and ranges of characters NOT to match
-  [#] Escapes the '#'
-  [&lowast;] Escapes the '*'


### SQL Server

[see: w3schools.com](https://www.w3schools.com/sql/sql_wildcards.asp)

-  [charlist] Defines sets and ranges of characters to match
-  [^charlist] Defines sets and ranges of characters NOT to match
-  [^charlist] Defines sets and ranges of characters NOT to match

