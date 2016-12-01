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
