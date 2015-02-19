
In procedural terms, processing tables is unavoidably about looping over rows and doing something with the data based on knowledge of the columns.

### Iterating and streaming

As iteration is king, all tables are `Iterable`s of `Row`s:

```java
for (Row r : table) ...
```

as well as `Stream`s thereof:

```java
table.stream()...;
```

There are also usual shortcuts:

```java
table.forEach(r -> ...);
```

and parallelisation hints:

```java
table.parallelStream().forEach(r->..)
```

**note**: *streaming is for both [materialised and streamed](Materialised-or-Streamed%3F) tables. It's the logical companion to streamed tables, and can get you quite far with little memory demands. It can work well with materialised tables too for its expressiveness and parallelisation support.*

### Transformations

Transforms are a convenience built on stream. If you have a function that maps rows onto rows, you can transform a table into one that of mapped rows, e.g.:


```java
Table transformed = table.with(r->...);
```

the table you get back is streamed, its rows will exist precisely when you need them to. It's otherwise a perfectly normal table and that you can materialise, iterate, stream, and further transform at your heart's content.

For example, here's how you can drop columns off a table you don't care to keep intact (e.g. a table taken from CSV data).

```java 
Table pruned =  table.with(r->remove("col1","col2",));
```

and here is how you can slice a table:

```java
Table slice = table.with(r->extract("col1","col2"));
```

or copy it:

```java
Table clone = table.with(Row:new);
```

Copying is common enough to deserve dedicated support on all tables:

```java
Table clone = table.copy();
```

### Indexing and Grouping

Table processing tends to follow common patterns, and `tabular` supports some of these as operations.

Take indexing, for example. You have a table and want to index its rows by the value of some of its columns. This then allows you to lookup rows quickly in the context of a broader task.

Star-import `TableOperations` and do:

```java
Map<String,Row> codes = index(table).using("iso3");
```

this iterates over rows and yields keys for each non-null, non-empty value of "iso3". Composite keys are also possible:

```java
Map<String,Row> authors = index(table).using("surname","name");
```

If two rows yield the same key, only the last row ends up in the index. If this is not what you're after, do not index the table, group its rows instead:

```java
Map<String,List<Row>> authors = group(table).by("surname","name");
```
Finally, if you don't need to lookup rows but want to know there are some with certain values in certain columns, build an "existence" index:

```java
Map<String,Void> codes = indexist(table).using("code");
```

this makes sense for [streamed tables](Materialised-or-Streamed%3F), as it avoids accumulating their rows in memory.


### Joins

Indexing and grouping are straightforward, joining is just a little bit more involved. You have two tables `t1` and `t2` and want to concatenate the rows of the first with those of the second which have the same values in one more given columns. For example, you want to chain a row of `t1` with a row of `t2` because they have the same value in, say, a column "code". 

Here we go:

```java
join(t1).with(t2).basedOn(match("code"));
``` 

You have now mutated `t1` as intended. Note that:

* joins materialise tables, if they weren't before.
* joins are destructive, if a join fails en-route, all the previous changes will not roll back. This is intentional, and it wastes memory in the positive case and everytime this 'transactional' behaviour is not required. If integrity is important to your case, copy the table before the join. 

Matching columns do not need to have the same name (as most often they won't):

```java
join(t1).with(t2).basedOn(match("code","zcode"));
```

and there can be more than one matching column:

```java
join(t1).with(t2).basedOn(match("code","zcode"),match("other","rest"));
```

Finally, you can specify how to process two matching rows when the default logic of chaining them up is not quite what you want:

```java
join(t1).with(t2).using((r1,r2)->...).basedOn(...);
```

You can do pretty much anything in there, for example remove or add selected columns from `t1`'s rows:

```java
join(t1).with(t2).using((r1,r2)-> r1.set("newflag", r2.has("test"))).basedOn(...);
```

here we add a column "newflag" with a boolean value that depends on the existence of a certain column "test" in matching of `t2`.

There's one important gotcha here:

**note**: if you take control on how to process matching rows, then you're responsible for handling columns. 

`tabular` can no longer assume that `t1` should have all the columns of `t2` because it does not know what you plan to do to rows. For example, here you just want to add a "new flag" column, and that's up to you, e.g.:

```java
t1.columns().add("newflag");
```

How about rows that are not matched? What if we want to set "newflag" to `false` *precisely* on those that did not match? That's where `fallback()` kicks in:

```java
join(t1).with(t2).fallbackWith(r-> r1.set("newflag", false).basedOn(...);
```