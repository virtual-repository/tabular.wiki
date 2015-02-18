
In procedural terms, processing tables is unavoidably about looping over rows and doing something with the data based on knowledge of the columns.

### Iterating and streaming

As iteration is king, all tables are `Iterable`s of `Row`s:

```
for (Row r : table) ...
```

as well as `Stream`s thereof:

```
table.stream()...;
```

There are also usual shortcuts:

```
table.forEach(r -> ...);
```

and parallelisation hints:

```
table.parallelStream().forEach(r->..)
```

**note**: *streaming is for both [materialised and streamed](Materialised-vs.-Streamed) tables. It's the logical companion to streamed tables, and can get you quite far with little memory demands. It can work well with materialised tables too for its expressiveness and parallelisation support.*

### Transformations

Transforms are a convenience built on stream. If you have a function that maps rows onto rows, you can transform a table into one that of mapped rows, e.g.:


```
Table transformed = table.with(r->...);
```

the table you get back is streamed, its rows will exist precisely when you need them to. It's otherwise a perfectly normal table and that you can materialise, iterate, stream, and further transform at your heart's content.

For example, here's how you can drop columns off a table you don't care to keep intact (e.g. a table taken from CSV data).

``` 
Table pruned =  table.with(r->remove("col1","col2",));
```

and here is how you can slice a table:

```
Table slice = table.with(r->extract("col1","col2"));
```
### Joins

Table processing tends to follow common patterns, and `tabular` supports some of these as operations.

Take joining two tables, for example. You have two tables `t1` and `t2` and want to concatenate the rows of the first with those of the second which have the same values in one more given columns. For example, you want to chain a row of `t1` with a row of `t2` because they have the same value in, say, a column "code". 

Start-import `TableOperations` and do:

```
join(t1).with(t2).basedOn(match("code"));
``` 

You have now mutated `t1` as intended, and if it was a streamed table before, now it is materialised.
```

Matching columns do not need to have the same name (as most often they won't):

```
join(t1).with(t2).basedOn(match("code","zcode"));
```

and there can be more than one matching column:

```
join(t1).with(t2).basedOn(match("code","zcode"),match("other","rest"));
```

Finally, you can specify how to process two matching rows when the default logic of chaining them up is not quite what you want:

```
join(t1).with(t2).using((r1,r2)->...).basedOn(...);
```

You can do pretty much anything in there, for example remove or add selected columns from `t1`'s rows:

```
join(t1).with(t2).using((r1,r2)-> r1.add("newflag", r2.has("test"))).basedOn(...);
```

here we add a column "newflag" with a boolean value that depends on the existence of a certain column "test" in matching of `t2`.