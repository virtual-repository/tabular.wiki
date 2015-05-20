
Procedurally speaking, processing tables is unavoidably about iterating over rows and crunch their values based on some knowledge of the columns.

### Iterating and streaming

As iteration is king, all tables are `Iterable`s of `Row`s:

```java
for (Row r : table) ...
```

as well as `Stream`s thereof:

```java
table.stream()...;
```

With the usual shortcuts:

```java
table.forEach(r -> ...);
```

and parallelisation hints:

```java
table.parallelStream().forEach(r->..)
```

**note**: *streaming is for both [materialised and streamed](Materialised-or-Streamed%3F) tables. It's the logical companion to streamed tables, and can get you quite far with little memory demands. It can work well with materialised tables too for its expressiveness and parallelisation support.*

### Transformations

Transforms are a convenience built on streams. Take any function from rows to rows and use it to transform tables:


```java
Table transformed = table.with(r->...);
```

you get back a streamed table, its rows will be there when you need to process them and not before or after. It's a perfectly normal table otherwise, which you can materialise, iterate, stream, and further transform at your heart's content.

For example, you can drop columns off a table:

```java 
Table pruned =  table.with(r->remove("col1","col2",...));
```

or take a slice of it:

```java
Table slice = table.with(r->extract("col1","col2",...));
```

or copy it:

```java
Table clone = table.with(Row:new);
```

Copying is common enough that all tables can do it:

```java
Table clone = table.copy();
```

That's for the rows, how about columns? Transforms make a shallow copy: original and transform have different sets of shared columns.

### Indexing and Grouping

Table processing tends to follow common patterns, and `tabular` supports some of these as **operations**.

Take _indexing_, for example. You have a table and want to lookup their rows by the value of some column (typically in the middle of a larger task).

Star-import `TableOperations` and do:

```java
Map<String,Row> codes = index(table).using("iso3");
```

this iterates over rows and yields keys for each non-null, non-empty value of "iso3". Composite keys are also possible:

```java
Map<String,Row> authors = index(table).using("surname","name");
```

You can also index a particular column instead of the whole row: 

```java
Map<String,String> authors = index(table).for("name").using("surname");
```

now you get back a map that associates names to surnames, not rows. 

What if two rows yield the same key? Then only the last row ends up in the index. If this is not what you're after, do not index the table, _group_ its rows instead:

```java
Map<String,List<Row>> authors = group(table).by("surname","name");
```

Maybe you don't need to lookup rows, only know if there are some with certain values in certain columns. Then build an "existence" index:

```java
Map<String,Void> codes = indexist(table).using("code");
```

this makes sense for [streamed tables](Materialised-or-Streamed%3F), as it doesn't accumulate rows in memory for nothing.


### Joins

Indexing and grouping are straightforward, _joining_ is just a little bit more involved.

You have two tables `t1` and `t2` and want to concatenate the rows of the first with those of the second which have the same values in some column. For example, you want to chain a row of `t1` with a row of `t2` because they have the same value in, say, a column "code". 

Here we go:

```java
join(t1).with(t2).basedOn(match("code"));
``` 

This does what you expect, including adding `t2`'s columns to `t1` (except "code").

Note that:

* joins materialise tables if they weren't before.
* joins are destructive, if a join fails en-route, all the changes up to that point will not roll back. This is intentional, it avoids the overhead of conservative assumptions. If integrity is important to your case, copy the table before the join. 

Matching columns do not need to have the same name (and most often they won't):

```java
join(t1).with(t2).basedOn(match("code","zcode"));
```

and there can be more than one matching column:

```java
join(t1).with(t2).basedOn(match("code","zcode"),match("other","rest"));
```

Again, here "zcode" and "rest" are not added to `t1`.

You can also say what to do with matching rows if the default logic of chaining them up is not quite what you want:

```java
join(t1).with(t2).using((r1,r2)->...).basedOn(...);
```

You can do pretty much anything in there, for example remove or add selected columns from `t1`'s rows:

```java
join(t1).with(t2).using((r1,r2)-> r1.set("newflag", r2.has("test"))).basedOn(...);
```

here we add a column "newflag" with a boolean value that depends on the existence of a certain column "test" in matching of `t2`.

There's one important gotcha here:

**note**: if you take control on matching rows, then you're responsible for column too. 

`tabular` can no longer assume that `t1` should have all the columns of `t2` because it does not know what you plan to do to rows. For example, here you just want to add a "new flag" column, and that's up to you, e.g.:

```java
t1.columns().add("newflag");
```

How about rows that are not matched? What if we want to set "newflag" to `false` *precisely* on those that did not match? That's where `fallback()` kicks in:

```java
join(t1).with(t2).fallbackWith(r-> r1.set("newflag", false).basedOn(...);
```