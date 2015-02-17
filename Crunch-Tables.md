All tables are `Iterable`s of `Row`s:

```
for (Row r : table) ...
```

as well as `Stream`s thereof:

```
table.stream()...;
```

There are alo usual shortcuts:

```
table.forEach(r -> ...);
```

and parallelisation hints:

```
table.parallelStream().forEach(r->..)
```