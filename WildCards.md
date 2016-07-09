## Wild card 

All SQL queries and &lt;Search String> (Search Term) supports the following wild cards:

- &#35;WC#  no or arbitrary characters
- '*' or '%' no or arbitrary characters
- '_' or '?' one arbitrary character

The wild cards are translated to the DB specific wild card of the current DB (database).

### Example

- 'myString*' finds everything which starts with 'myString'
- 'myString%' finds everything which starts with 'myString' 
- 'myString#WC#' finds everything which starts with 'myString'    
- 'my_String' finds everything which starts with 'my' follwed by one character and by the string 'String'   
