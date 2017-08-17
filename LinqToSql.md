## LINQ to SQL

You find standard SQL somehow old, limited, difficult to learn and a lot of dialects? You think a Compiler can find a lot of your typos, Then give LINQ to SQL a try. You have two possibilities:

- [LINQPad](LinqPad) as an interactive query and debugging tool, database independent, C#, F#, VB
- Develop your [Add-Ins](AddIn) with LINQ to SQL (C#, F#, VB), [see example](LinqToSql#add-in-with-linq-to-sql)


The best: All the solutions are database independent, and you can explore them in hoTool, Project AddInSimple.

### Add-In with LINQ to SQL

You find two examples to tinker with in [AddInSimple](Implementation). In essence:

- Determine Database and connection string
- Run LINQ query to DataTable
- Output DataTable to EA Model Search 
- Enjoy

#### The results

Try it with [AddInSimple](AddIn) and the Example Database.

![](images/LinqToSqlExample2.png)
![](images/LinqToSqlExample3.png)


#### Control code

                // Advanced LINQ to SQL example
                case MenuShowRunLinq2DbAdvanced:
                    // get connection string of repository
                    connectionString = LinqUtil.GetConnectionString(repository, out provider);

                    // Run LINQ query to dataTable
                    dt = LinqUtil.RunLinq2DbAdvanced(provider, connectionString);
                    // Make EA xml
                    OrderedEnumerableRowCollection<DataRow> rowsAdvanced = from row in dt.AsEnumerable()
                        orderby row.Field<string>(dt.Columns[0].Caption)
                        select row;
                    xml = Util.MakeXml(dt, rowsAdvanced);

                    // Output to EA
                    repository.RunModelSearch("", "", "", xml);
                    break; 

#### Query code

- Query "countObjectTypes" for number of objects
- Query "q" for all object_types, grouped with some results for each object_type
- Query countReq for number of requirements
- Query "q1" for all requireents, grouped by stereotype with some results for each requirement type
- var sum = q.Concat(q1); // combine the two queries
- // return as table to easily convert to EA xml by xml = Util.MakeXml(dt, rowsAdvanced);
- return sum.ToDataTable(); 

       public static DataTable RunLinq2DbAdvanced(IDataProvider provider, string connectionString)
       {
        using (var db = new DataModels.EaDataModel(provider, connectionString))
        {
            // Total amount of Object_Types
            var countObjectTypes = db.t_object.Count();

            // All object_types summary:
            // - Type
            // - Count
            // - Percentage
            // - Total count of object_types
            var q =
            (from c in db.t_object.AsEnumerable()
                group c by c.Object_Type into g
                orderby g.Key

                select new
                {
                    Type = $"{g.Key}",
                    Prozent = $"{ (float)g.Count() * 100 / countObjectTypes:00.00}%",
                    Count = g.Count(),
                    Total = countObjectTypes
                });


            // Requirement summary:
            // - Type
            // - Count
            // - Percentage
            // - Total count of requirements
            var countReq = db.t_object.Where(e => e.Object_Type == "Requirement").Count();
            var q1 =
            (from c in db.t_object.AsEnumerable()
                where c.Object_Type == "Requirement"
                group c by c.Stereotype into g
                orderby g.Key

                select new
                {
                    Type = $"Req:<<{g.Key}>>",
                    Prozent = $"{ (float)g.Count() * 100 / countReq:00.00}%",
                    Count = g.Count(),
                    Total = countReq
                });

            // Concatenate Object Types with Requirement Types
            var sum = q.Concat(q1);

            // return as DataTable
            return sum.ToDataTable();

        }
      }

#### Useful hoTools functions

| Signature                                              | Description                               |
|--------------------------------------------------------|-------------------------------------------|
| string = GetConnectionString(repository, out provider) | Get provider and connection string from EA|
| xml = Util.MakeXml(dt, rowsAdvanced)                   | Get EA XML from DataTable and the query rowsAdvanced |

#### Get rowsAdvanced

                    // Make EA xml from DataTable
                    OrderedEnumerableRowCollection<DataRow> rowsAdvanced = from row in dt.AsEnumerable()
                        orderby row.Field<string>(dt.Columns[0].Caption)
                        select row;
                    // Convert query into xml
                    xml = Util.MakeXml(dt, rowsAdvanced);
                    // Output to EA
                    repository.RunModelSearch("", "", "", xml);

You find everything in hoTools Project AddInSimple! Search for "case MenuShowRunLinq2DbAdvanced:".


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

- Interactive query tool [LINPad](https://www.linqpad.net/#db)
- In your [Add-In](AddIn) to easily handle complex queries database independent
- Database independent
- IntelliSence and AutoComplete
- Compiler verifies against EA Datbase (no typos)
- Comprehensive debug features


### References

- [AddInSimple](AddIn) to show the basics
- [LINQPad for SQL](https://www.linqpad.net/#db)
- [LINQPad for command line](https://www.linqpad.net/lprun.aspx), call from EA
- [LINQPad predicate builder](http://www.albahari.com/nutshell/predicatebuilder.aspx)
- [LINQPad Tips & Tricks by Dan Clarke](https://www.danclarke.com/linqpad-tips-and-tricks)
- [LINQ to SQL driver](https://github.com/linq2db/linq2db/wiki)
- [Tips&Tricks](Tips&Tricks)
- [Implementation](Implementation#Structure)






You find standard SQL somehow old, limited, difficult to learn and a lot of dialects? You think a Compiler can find a lot of your typos, Then give LINQ to SQL a try. You have two possibilities:

- [LINQPad](LinqPad) as an interactive query and debugging tool, database independent, C#, F#, VB
- Develop your [Add-Ins](AddIn) with LINQ to SQL (C#, F#, VB), [see example](LinqToSql#add-in-with-linq-to-sql)


The best: All the solutions are database independent, and you can explore them in hoTool, Project AddInSimple.


### Example LINQPad

Get the count of your Requirement types and a bit more... Try to implement it in SQL. 

![](images/LinqToSqlExample1.png)

You can export the [LINPad](https://www.linqpad.net/#db) results to [Excel](export-to-excel),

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


#### Look inside

- Write queries database independent
- Combine queries like "query", "countReq",..
- IntelliSence, Autocomplete, Compiler finds your typos
- Arbitrary complex queries without the limitations of SQL and the different dialects
- Use code (C#,VB, F#)
- Same query independent of Database (all EA Databases supported)
- [LINPad](https://www.linqpad.net/#db) as an interactive query and debugging tool
- Interactive develop, debug and see your valuable EA data on the spot
- Use it in your [Add-In](AddIn) (hoTools use LINQ to SQL, [AddInSimple](AddIn#AddInSimple) has to examples)

 

### Summary

LINQ to SQL is the solution for complex queries: 

- Interactive query tool [LINPad](https://www.linqpad.net/#db)
- In your [Add-In](AddIn) to easily handle complex queries database independent
- Database independent
- IntelliSence and AutoComplete
- Compiler verifies against EA Datbase (no typos)
- Comprehensive debug features


### References

- [AddInSimple](AddIn) to show the basics
- [LINQPad for SQL](https://www.linqpad.net/#db)
- [LINQPad for command line](https://www.linqpad.net/lprun.aspx), call from EA
- [LINQPad predicate builder](http://www.albahari.com/nutshell/predicatebuilder.aspx)
- [LINQPad Tips & Tricks by Dan Clarke](https://www.danclarke.com/linqpad-tips-and-tricks)
- [LINQ to SQL driver](https://github.com/linq2db/linq2db/wiki)
- [Tips&Tricks](Tips&Tricks)
- [Implementation](Implementation#Structure)







