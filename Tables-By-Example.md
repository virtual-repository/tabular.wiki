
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
                ...*more&..); 
```

and that's a `2xN` table. `$` makes arrays, the first one is of columns, the others are the rows.  

The table is an `Iterable` of `Row`s:

```
for (Row r : table) ...
```

but also a `Stream` thereof:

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
r.forEach(v -> ...);
...
r.stream()....
```

See [the API](src/main/java/api/tabular/Row.java).