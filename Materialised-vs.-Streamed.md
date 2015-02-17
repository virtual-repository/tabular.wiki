
When you [make tables](Make-Tables) in Java, all their data is in memory at the same time and you can iterate over it or stream it as many times as you like. The tables are *materialised*.

When you [parse tables](Parse-and-Serialise-Tables) from CSV data, nothing is in memory until you start iterating over it or streaming it. That brings rows into memory one at the time, and - if you don't accumulate them - they will not come back. These tables are *streamed* and can be iterated only once.

**Note**: *all tables can processed in a streaming fashion, but not all tables are streamed*.

You can check for the type of a table:

```
if (table.materialised()) ...
```

You can also force materialisation:

```
MaterialisedTable mt = table.materialise();
```

If the table is streamed, it is consumed and the rows are accumulated in another table. If the table is already materialised, you simply get it back at no extra cost (there's no copy).

In both cases, you get back an extended interface, `MaterialisedTable`, which gives many ways to add and remove rows, as well as to show row count. Mutability makes sense only for materialised tables.