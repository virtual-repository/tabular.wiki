
In `tabular`, tables come and leave memory as CSV data.  

CSV is many things but "self-describing" is not one of them. There is no parsing or serialising some without *directives* that tell about the physical properties of the data: delimiters, quote characters, encodings, headers etc.

Star-import `Tables` and build some, e.g.:

```
Csv csv = csv();
``` 

That gets you lots of defaults: commas as delimiter, the local default encoding, quotation marks, and the assumption that the data starts with a header of column names. Override as required:

```
csv = csv().delimiter('\t`).encoding("UTF-16").hasHeader(false);
``` 

then use the directives to make a table:

```
Table t = table().from(csv).in(...);
```

what's missing about is the source. You have three options: 

* an all-encompassing `InputStream` (note: you provide it, you close it);
* a `Path` on the file system;
* a in-memory `String` that for some (not so likely) reason you have at hand.

e.g.:

```
Table t = table().from(csv).at(Paths.get("src/test/resources/codes.txt"));
```

At this point, you haven't parsed anything yet. What you have is a [streamed](Materialised-vs.-Streamed) `Table` which you can materialise or otherwise consume.

---

The other half of the story is about returning a table to CSV. And you need directives again, as the table may not originate  from CSV in the first place. Even if it did, you may want to serialise it differently.

Configure as above, and then:

```
csv.serialise(table, ...);
```

what's missing there is the sink, and there you have these options:

* an all-encompassing `OutputStream` c;
* a `Path` on the file system.

Alternatively, you pass nothing, serialisation in memory, and you get back an `InputStream`:

```
InputStream stream = csv.serialise(table);
```
This may be useful if you have some generic reader downstream, such as a network-facing library. Note again: you consume the stream, you close it.

---

A couple of directives have a special role. You can set the number of rows to be parsed or serialised, e.g.:

```
 csv.rows(100);
```
 
See that as an optimisation that works *horizontally* on the data, e.g. if you're building a preview for your users.

You can also limit the or control the columns that are parsed or serialised, e.g.:

```
 csv.columns().add("c1");
```

or with the shortcut:

```
 csv.with("c1");
```


During parsing, this directive supersedes any header that may be in the data: if there is one, it is discarded. Similarly, when serialising a table, this directive supersedes any column already set on the table.

Note that: <p>

* when parsing or serialising, rows are truncated to match the expected number of columns. 
* when parsing or serialising, `this directive is always set to the columns that have been actually used in the process.