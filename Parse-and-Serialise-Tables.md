
In `tabular`, tables come and leave memory in the form CSV-like data.  

CSV is many things but "self-describing" is not one of them. To read and write it, you must provide **directives** that describe the physical properties of the data: delimiters, quote characters, encodings, headers, etc. When reading, directives describe the data as it is. When writing, they describe how you want it. 

Star-import `Tables` and build some directives, e.g.:

```
Csv csv = csv();
``` 

That gets you all the defaults directives: commas as delimiter, the local default encoding, quotation marks, and the assumption that the data starts with a header of column names. Override as required, e.g.:

```
csv = csv().delimiter('\t`).encoding("UTF-16").hasHeader(false);
``` 

You can the use directives to parse or write a table, as required.

---

Let's start with parsing:

```
Table t = csv....parse();
```

or, if you prefer a table-centric idiom:

```
t = table().from(csv)...;
```

in either case, replace the suspension dots with the source. You have three options here: 

* the data may be `in()` an `InputStream` (note: you provide it, you close it);
* or `at()` a `Path` on the file system;
* a `in()` an in-memory `String` that for some (not so likely) reason you already have at hand.

e.g.:

```
t = csv.parse().at(Paths.get("src/test/resources/codes.txt"));
t =  table().from(csv).in(..mynetworkstream..);
```

Note that, at this point, you haven't parsed anything yet. What you have is a [streamed](Materialised-vs.-Streamed) table which you can materialise or directly consume otherwise.

---

You also use directives to write out a table as CSV. You use directives again, as the table may not originate from CSV in the first place. Even if it did, you may want to serialise it differently.

Configure directives as above, and then:

```
csv.serialise(table)...;
```

where you replace the suspension dots with a sinks. Your options are:

* serialise `to()` an `OutputStream`;
* serialise `at()` a `Path` on the file system.

Alternatively, you can serialise in memory and get an `InputStream`:

```
InputStream stream = csv.convert(table);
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