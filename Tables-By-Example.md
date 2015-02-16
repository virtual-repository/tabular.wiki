
Let's write some tables in Java, they way you'd write fixtures in your tests.  

First, star-import all the statics in `Tables`:

```
import static api.tabular.Tables.*;

``` 

 (I configure `eclipse` to do that as soon as I import a single static member.)

The fastest way to a table is this:

```
Table t = table($("c1","c2"), 
                $("v1","v2"), 
                $("v3","v4"), 
                ...); 
```

and that's a `2xN` table. `$` makes arrays, the first one is of columns, the others are the rows.  

For readability, you can be more explicit:

```
Table t = cols("c1","c2")
           .row("1","2")
           .row("3","4")
           ...end();
```

or anything in between:

```
Table t2 = table().with($("c1","c2"),$("1","2"),$("3","4"));
Table t3 = table().cols("c1","c2")
                  .rows($("1","2"),$("3","4"));
```


In all cases, tables are `Iterable`s of `Row`s:

```
for (Row r : table) ...
```

but also `Stream`s thereof:

```
table.stream()...;
```

with the usual shortcuts:

```
table.forEach(r -> ...);
```

and parallelisation hints:

```
table.parallelStream().forEach(r->..)
```

### Rows

Rows wrap `String` maps, you can get, set, remove, and check columns:

```
 row.get("c1");
 row.getOr("c1","fallback");
 row.set("c1","newval");
 row.remove("c1");
 row.has("c1")
```

All of the above works in bulk, with both varargs and `Iterable` parameters so that you don't get to adapt jets in the middle of your code. And you can chain where it makes sense:

```
 if (row.has("c1","c2"))
   row.set("c3","v3").remove("c4","c5");
```

You can merge in other `Row`s:

```
row.merge(row2,row3,...);
```

or extract sub-rows:

```
Row sub = row.extract("c2","c3);
``` 

And you can iterate over rows:

```
for (String val : row) ...
```

or stream their values:

```
r.stream()....
```

again, with shortcuts:

```
r.forEach(v -> ...);
```