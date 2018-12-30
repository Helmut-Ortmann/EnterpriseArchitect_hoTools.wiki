# Metric

For processes like SPICE and Functional Safety you need

- Metrics
  - Amount what is traced
  - Amount what isn't traced
  - [Charts](#Charts)
  - [Analyze with Excel & Co](#Excel)
- Tables and Matrixes

Beneath you see some mechanism to accomplish metrics and visualisations. Always keep in mind:

- Diagrams are powerful to communicate understanding
- Tables and Matrixes are powerful to find and analyse
- [Charts](Charts) help you get the big picture
- [Excel & Co](#Excel) suits you well for advanced requirements
- [Scripts](https://github.com/Helmut-Ortmann/EnterpriseArchitect_ScriptDotNet) and advanced analyse-tools like [LinqPad](https://www.linqpad.net/) help you to dig deep in the data

## Check sql

SQL is your basic tool to accomplish this. Here you find some useful references.

- [EXISTS](https://www.w3schools.com/sql/sql_exists.asp)
- [ANY](https://www.w3schools.com/sql/sql_any_all.asp), true if any of the sub-query values meet the condition
- [ALL](https://www.w3schools.com/sql/sql_any_all.asp), true if all of the sub-query values meet the condition
- [Group by](https://www.w3schools.com/sql/sql_groupby.asp)
- [JOIN](https://www.w3schools.com/sql/sql_join.asp)
  - [LEFT JOIN](https://www.w3schools.com/sql/sql_join_left.asp)
  - [RIGHT JOIN](https://www.w3schools.com/sql/sql_join_right.asp)
- [Subquery](https://community.modeanalytics.com/sql/tutorial/sql-subqueries/)
- Functions
  - [ACCESS](https://www.w3schools.com/sql/sql_ref_msaccess.asp)
- [UNION](https://www.w3schools.com/sql/sql_union.asp)

## Combine Multiple columns

```sql
select "Count Objects" As Metric, t1.CountAll, t2.CountClass, t3.ClassWithOutLinks, t4.ClassWithInLinks, t5.ClassNoLinks, t6.ClassWithLinks, t5.ClassNoLinks + t6.ClassWithLinks As [Sum Classes to check]
from
    (Select count(o.name) As CountAll from t_object o ) As t1,
    (Select count(o.name) As CountClass from t_object o where o.object_type = "Class") As t2,
    (Select count(o.name) As ClassWithOutLinks
        from t_object o where o.object_type = "Class" AND exists (select * from t_connector c where c.start_object_id = o.object_id) ) as t3,
    (Select count(o.name) As ClassWithInLinks
        from t_object o where o.object_type = "Class" AND exists (select * from t_connector c where c.end_object_id = o.object_id) ) as t4,
    (Select count(o.name) As ClassNoLinks
         from t_object o where o.object_type = "Class" AND NOT exists (select * from t_connector c where c.end_object_id = o.object_id or c.start_object_id = o.object_id) ) as t5,
    (Select count(o.name) As ClassWithLinks
        from t_object o where o.object_type = "Class" AND exists (select * from t_connector c where c.end_object_id = o.object_id or c.start_object_id = o.object_id) ) as t6

```

![Multiple Comumns](images/MetricsMultipleColumns.png)

## Combine Multiple rows

```sql
select "Count Classes" As Metric, t2.Count, t3.WithOutLinks As [with Out-Links], t4.WithInLinks As [with In-Links], t5.NoLinks as [no Links], t6.WithLinks as [with Links],
        t5.NoLinks + t6.WithLinks As [Sum to check]
from
    (Select count(o.name) As Count from t_object o where o.object_type = "Class") As t2,
    (Select count(o.name) As WithOutLinks
        from t_object o where o.object_type = "Class" AND exists (select * from t_connector c where c.start_object_id = o.object_id) ) as t3,
    (Select count(o.name) As WithInLinks
        from t_object o where o.object_type = "Class" AND exists (select * from t_connector c where c.end_object_id = o.object_id) ) as t4,
    (Select count(o.name) As NoLinks
         from t_object o where o.object_type = "Class" AND NOT exists (select * from t_connector c where c.end_object_id = o.object_id or c.start_object_id = o.object_id) ) as t5,
    (Select count(o.name) As WithLinks
        from t_object o where o.object_type = "Class" AND exists (select * from t_connector c where c.end_object_id = o.object_id or c.start_object_id = o.object_id) ) as t6

UNION
select "Count Parts" As Metric, t2.Count, t3.WithOutLinks, t4.WithInLinks, t5.NoLinks, t6.WithLinks, t5.NoLinks + t6.WithLinks
from
    (Select count(o.name) As Count from t_object o where o.object_type = "Part") As t2,
    (Select count(o.name) As WithOutLinks
        from t_object o where o.object_type = "Part" AND exists (select * from t_connector c where c.start_object_id = o.object_id) ) as t3,
    (Select count(o.name) As WithInLinks
        from t_object o where o.object_type = "Part" AND exists (select * from t_connector c where c.end_object_id = o.object_id) ) as t4,
    (Select count(o.name) As NoLinks
         from t_object o where o.object_type = "Part" AND NOT exists (select * from t_connector c where c.end_object_id = o.object_id or c.start_object_id = o.object_id) ) as t5,
    (Select count(o.name) As WithLinks
        from t_object o where o.object_type = "Part" AND exists (select * from t_connector c where c.end_object_id = o.object_id or c.start_object_id = o.object_id) ) as t6

Order by 1

```

![Multiple Rows and Comumns](images/MetricsMultipleRowsAndColumns.png)

## Package, Tagged Value

You have to use a LEFT JOIN for Tagged Values because of possible NULL values.

```sql
select o.ea_guid AS CLASSGUID , o.object_type AS CLASSTYPE,
    p.Name as [Package], o.name As [Requirement],  
    Left(o.Note,100) As [Description],
    pASIL.Value  As ASIL
from (t_object o
inner join t_package p on o.Package_id = p.Package_id)
left join t_objectproperties pASIL on pASIL.object_id = o.object_id

where
o.object_type = "Requirement"
order by 3, 4, 6
````

![Tagged Values](images/MetricsTaggedValues.png)

## GROUP BY

Use the column number, here count(2), instead of count(pASIL.Value), to also count NULL values of the ASIL level.

```sql
select
    p.Name as [Package],
    pASIL.Value As ASIL,
    count(2) As Count
from (t_object o
inner join t_package p on o.Package_id = p.Package_id)
left join t_objectproperties pASIL on pASIL.object_id = o.object_id

where
o.object_type = "Requirement"

group by p.Name,pASIL.Value
order by 1,2
````

![Tagged Values](images/MetricsGroupBy.png)

## Use Model View

### SQL

```sql
select
    p.Name as [Package],
    pASIL.Value As ASIL,
    count(2) As Count
from (t_object o
inner join t_package p on o.Package_id = p.Package_id)
left join t_objectproperties pASIL on pASIL.object_id = o.object_id

where
o.object_type = "Requirement"

group by p.Name,pASIL.Value
order by 1,2
```

![ModelView](images/MetricModelView.png)

### Edit the View

With Context Menu, Edit List View you have powerfull list functions:

- Filter
- Sort
- Choose column
- Navigate to  Browser/Diagram

![ModelView](images/MetricModelViewEditListView.png)
![ModelView](images/MetricModelViewEdit.png)

## Charts

![Different Visualisations](images/MetricsCharts.png)

### Bar

![Different Visualisations](images/MetricStandardChartBar.png)

```sql
select    pASIL.Value As [Series],
    p.Name As [GroupName]
from (t_object o
inner join t_package p on o.Package_id = p.Package_id)
left join t_objectproperties pASIL on pASIL.object_id = o.object_id

where
o.object_type = "Requirement"
```

### Pie

![Different Visualisations](images/MetricStandardChartPie.png)

```sql
select    pASIL.Value As [Series]
from (t_object o
inner join t_package p on o.Package_id = p.Package_id)
left join t_objectproperties pASIL on pASIL.object_id = o.object_id

where
o.object_type = "Requirement"
```

## Excel

You can export Searches to Excel & Co for further analysis.

### EA Standard

1. Run the SQL Query with EA
2. Export to CSV or use the Clipboard

### hoTools

[hoTools](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools) allows you to run Queries to Excel, [Export to Excel](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Export).

## References

- [EA Charts](https://sparxsystems.com/enterprise_architect_user_guide/14.0/model_publishing/charts.html)
- [EA Charts pdf](https://www.sparxsystems.com/resources/user-guides/publish/charts.pdf)
- [hoTools Export to Excel](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Export)
- [LinqQPad](https://www.linqpad.net/)
- [Why LINQ beats SQL](https://www.linqpad.net/WhyLINQBeatsSQL.aspx)
- [Scripting with .NET, C#, VB, F#, C++, Java](https://github.com/Helmut-Ortmann/EnterpriseArchitect_ScriptDotNet)