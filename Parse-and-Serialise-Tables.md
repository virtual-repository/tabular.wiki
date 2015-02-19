
In `tabular`, tables come and leave memory in the form CSV-like data.  

CSV is many things but "self-describing" is not one of them. To read and write CSV data, you provide **directives** that describe its physical properties: delimiters, quote characters, encodings, headers, etc. When reading, directives describe the data as it comes to you. When writing, they describe how you want it. 

Star-import `Tables` and build some directives, e.g.:

```java
Csv csv = csv();
``` 

That gets you all the defaults directives: commas as delimiter, the local default encoding, quotation marks, and the assumption that the data starts with a header of column names. Override as required, e.g.:

```java
csv = csv().delimiter('\t`).encoding("UTF-16").hasHeader(false);
``` 

You can then use directives to parse or write a table, as required.

### Read in

Let's start with parsing:

```java
Table t = csv.in(...stream...).parse();
```

Here the source is an `InputStream`, as may come from the network, the classpath, etc. It could alo have been a place on the file system:

```java
t = csv.at(Paths.get("src/test/resources/codes.txt")).parse();
```

or even a `String` that for some (not so likely) reason you already have at hand.

If you prefer to parse with a table-centric idiom, you can:

```java
t = table().from(csv).in(...stream...);
t = table().from(csv).in(...string...);
t = table().from(csv).at(Paths.get("src/test/resources/codes.txt"));
```

At this point, you haven't parsed anything yet. What you have is a [streamed](Materialised-or-Streamed%3F) table which you can materialise or directly consume otherwise.

### Write out

You also use directives to write out CSV data. This is because the table may not originate from CSV in the first place. Even if it did, you may want to serialise it differently.

Configure directives as above, and then:

```java
csv.serialise(table).to(...stream...);
```

Here the sink is an all-encompassing `OutputStream`, but could have been a (valid) path too:

```java
csv.serialise(table).at(Paths.get("src/test/resources/codes.txt"));
```

Alternatively, you can serialise in memory and get back an `InputStream` for some reader downstream (e.g. a network-facing library):

```java
InputStream stream = csv.convert(table);
```

**Note**: *all the streams that flow in our out the idioms above are for you to close*.

### Fine points

A couple of directives have a special role when both reading and writing. You can set the number of rows to be parsed or serialised, e.g.:

```java
 csv.rows(100);
```
 
See that as an *horizontal* optimisation on the data, e.g. if you're building a preview for your users.

You can also optimise *vertically* and limit columns that are parsed or serialised, e.g.:

```java
 csv.columns().add("c1","c2");
```

or with the shortcut:

```java
 csv.with("c1","c2");
```

When reading, the columns you specify supersede any header that may be in the data: if there is one, it is simply discarded. Similarly, when writing, they supersede the column of the table you are serialising. See it as an override over the number and/or names of columns.

You don't *have to* override, of course:

* when reading, the columns come from the header, and if there is no header, they are synthesised by looking at the first row (`column-1`, `column-2`, ...). If you have a UI in front of this, your users may then provide names for you. 

* when writing, the columns come from the table.

In all cases, and whether your read or write, note that:

* rows can always be "shorter" than columns, but "longer" ones will always be truncated. This is wether you intended it as an optimisation or not. If you don't want to subset the data, but some rows are actually "longer" than the number of columns, then you lose data. If this excess fat is important to you, set all the columns that are required to match the longest row. 

* `columns()` will always reflect the columns that `tabular` has actually used to read or write the data. If you hadn't specified before, you will find them there after. 

One final comment. If you combine `rows()` and `columns()`, you read or write a "top-left" subset of the data. Sometimes this is all you need. Often tough, you need to skip rows and columns with more flexibility than that. In these cases, you can use [stream transforms](Crunch-Tables). When reading, this comes at no extra cost: tables are streamed anyway and transforms do not accumulate more data in memory than you need to.