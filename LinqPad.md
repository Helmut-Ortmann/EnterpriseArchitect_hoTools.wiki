## LINQPad 

[LINQPad](https://www.linqpad.net/#db), the off the shelf database independent query and debugging tool. Get the most out of your EA model without the SQL limitations.

You find standard SQL somehow old, limited, difficult to learn and a lot of dialects? You think a Compiler can find a lot of your typos, Then give LINQ to SQL a try. You have two possibilities:

- [LINQPad](https://www.linqpad.net/#db) as an interactive query and debugging tool, database independent, C#, F#, VB
- Develop your [Add-Ins](AddIn) with LINQ to SQL (C#, F#, VB), [see example](LinqToSql#add-in-with-linq-to-sql)


The best: All the solutions are database independent, and you can explore them in hoTool, Project AddInSimple.


### Overview LINQPad

The off the shelf interactive query and debugging tool for:

-  Find in EA - everything without SQL limitations
-  Verify your EA models
-  Make metrics of your EA models
-  LINQ to SQL (all the possible EA databases)
-  LINQ to Object
-  LINQ to XML
-  C#, F#, VB, SQL
-  etc.

Write it once and use it for all your EA databases - regardless of location or type. Just connect your query with the new Database.


Let's see an example:

Get the count of your Requirement types and a bit more... Try to implement it in SQL. 

![](images/LinqToSqlExample1.png)

You can export the [LINQPad](https://www.linqpad.net/#db) results to [Excel](export-to-excel),

#### The LINQPad Query

    // Requirement summary:
    // - Type
    // - Count
    // - Percentage
    // - Total count of requirements
    var countReq = t_object.Where(e => e.Object_Type == "Requirement").Count();
    var query =
                            (from c in t_object.AsEnumerable()
                             where c.Object_Type == "Requirement"
                             group c by c.Stereotype into g
                             orderby g.Key
    
                             select new
                             {
                                 Type = (g.Key == null) ? "Simple" : $"<<{g.Key}>>",
                                 Prozent = $"{ (float)g.Count() * 100 / countReq:00.00}%",
                                 Count = g.Count(),
                                 Total = countReq
                             });
    query.Dump("EAExample JET, SqlServer, MySQL,..");

#### IntelliSense, Autocomplete

Let the Compiler find your typos.

![](images/LinqToSqlIntelliSense.png)

Just for fun: Try it with SQL.  

#### Export to Excel

![Export to Excel](images/LinqToSqlExportToExcel.png)

#### Look inside

- Write queries database independent
- Combine queries like "query", "countReq",..
- IntelliSence, Autocomplete, Compiler finds your typos
- Arbitrary complex queries without the limitations of SQL and the different dialects
- Use code (C#,VB, F#)
- Same query independent of Database (all EA Databases supported)
- [LINQPad](https://www.linqpad.net/#db) as an interactive query and debugging tool
- Interactive develop, debug and see your valuable EA data on the spot
- Use it in your [Add-In](AddIn) (hoTools use LINQ to SQL, [AddInSimple](AddIn#AddInSimple) has to examples)

#### Steps with LINQPad

- Create a new [connection](#connection) to your EA Database
- Assign this connection to the query at hand
- Enter the query and execute

![LINQPad Connections](images/LinqPadConnection.png)
 

##### Connection

On the left side of LINQPad you have to add possible connections to your EA Databases you want to query on:

- Add Connection
- Only once: Install wanted driver
  - View more drivers
  - Choose your driver (I have chosen LINQ to DB Driver (open source)
  - DownLoad and install
- Select driver
- Enter connection string
- Test

Note: The dialogs to parametrize a connection to a LINQ SQL Provider may differ. I've tested it with the linq2db driver. The linq2db driver e.g does't supports ODBC DSN names like "DSN=MyLovelyEA;".

![](images\LINQPadAddConnection.png)

#### Access

Provider=Microsoft.Jet.OLEDB.4.0;Data Source=c:\Program Files (x86)\Sparx Systems\EA\EAExample.eap;

![](images/LINQPadAddConnectionAccess.png)

#### SQL Server

If you use only SQL Server you can also stick to the standard SQL Server driver from Microsoft.

Server=localhost\SQLEXPRESS;Database=EAExample;Trusted_Connection=True;

#### MySQL

Server=localhost;Database=eaexamplemysql;Uid=;Pwd=;

### Trouble Shooting

Sometimes you get weird error messages. Something about SQL and LINQ to SQL can't...

Don't worry. LINQ to SQL tries to do a lot with SQL. Sometimes it easy doesn't add up. If you encounter such behavior: Force LINQ to work in memory.   

    // Process in memory to avoid SQL Access (e.g. string.Join(", ", isn't supported by Access SQL)
    var tempRead = read.ToList().AsEnumerable();                 //.Dump("Read in memory");
    var tempWrite = write.ToList().AsEnumerable();               //.Dump("Write in memory");;
    var combined = tempRead.Concat(tempWrite).AsEnumerable();    //.Dump("Combined in memory");

It's simple. Just write your query to list by "**write.ToList().AsEnumerable();**". After that, you can work with the query, and you are sure that LINQ to SQL doesn't translate it into SQL.

 

### Summary

LINQ to SQL is the solution for complex queries: 

- Interactive query tool [LINQPad](https://www.linqpad.net/#db)
- In your [Add-In](AddIn) to easily handle complex queries database independent
- Database independent
- IntelliSence and AutoComplete
- Compiler verifies against EA Datbase (no typos)
- Comprehensive debug features


### References

- [LINQ to SQL](LinqToSql)
- [AddInSimple](AddIn) to show the basics
- [LINQPad for SQL](https://www.linqpad.net/#db)
- [LINQPad for command line](https://www.linqpad.net/lprun.aspx), call from EA
- [LINQPad predicate builder](http://www.albahari.com/nutshell/predicatebuilder.aspx)
- [LINQPad Tips & Tricks by Dan Clarke](https://www.danclarke.com/linqpad-tips-and-tricks)
- [LINQ to SQL driver](https://github.com/linq2db/linq2db/wiki)
- [Tips&Tricks](Tips&Tricks)
- [Implementation](Implementation#Structure)





