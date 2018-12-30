# Metric

For processes like SPICE you need

- Metrics
- What is traces
- What isn't trced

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