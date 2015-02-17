
When you [make tables](Make-Tables) in Java, all their data is in memory at the same time and you can iterate over it or stream it as many times as you like. The tables are *materialised*.

When you [parse tables](Parse-and-Serialise-Tables) from CSV data, nothing is in memory until you start iterating over them, or streaming them. That brings rows into memory one at the time, and unless you accumulate them somewhere, once they're gone they're gone. These tables are *streamed* and can be iterated over only once.

Streamed table
**Note**: *all tables can processed in a [streaming fashion](Crunching_Tables), but not all tables are streamed*.

You can check for the type of a table:

```
if (table.materialised()) ...
```

and you can force materialisation:

```
MaterialisedTable mt = table.materialise();
```

If the table is streamed, it is consumed and the rows are accumulated in another table. If the table is already materialised, you simply get it back at no extra cost (there's no copy).

In both cases, you get back an extended interface, `MaterialisedTable`, which gives a row count and many ways to add and remove rows. After all, mutability makes sense only for materialised tables.


