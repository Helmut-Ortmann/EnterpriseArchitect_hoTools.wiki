## LINQ to SQL


You find standard SQL somehow old, limited, difficult to learn and a lot of dialects? Then give LINQ to SQL a try. You have two possibilities:

- [LINPad](https://www.linqpad.net/#db) as an interactive query and debugging tool, database independent, C#, F#, VB
- Develop your [Add-Ins](AddIn) with LINQ to SQL (C#, F#, VB)

to get the most out of your EA. The best: All the solutions are database independent.



### Example

Get the count of your Requirement types and a bit more... Try to implement it in SQL. 

![](images/LinqToSqlExample1.png)

### The Query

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

### Look inside

- Write queries database independent
- Combine queries like "query", "countReq",..
- Arbitrary complex queries without the limitations of SQL and the different dialects
- Use code (C#,VB, F#)
- Same query independent of Database (all EA Databases supported)
- [LINPad](https://www.linqpad.net/#db) as an interactive query and debugging tool
- Interactive develop, debug and see your valuable EA data on the spot
- Use it in your [Add-In](AddIn) (hoTools use LINQ to SQL, [AddInSimple](AddIn#AddInSimple) has to examples)
 
### Summary

LINQ to SQL is the solution for complex queries. As 

- interactive query tool [LINPad](https://www.linqpad.net/#db)
- in your [Add-In](AddIn) to easily handle complex queries database independent.



## References

- [AddInSimple](AddIn) to show the basics
- [LINQPad for SQL](https://www.linqpad.net/#db)
- [LINQ to SQL driver](https://github.com/linq2db/linq2db/wiki)
- [Tips&Tricks](Tips&Tricks)
- [Implementation](Implementation#Structure)







