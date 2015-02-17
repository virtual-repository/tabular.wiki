
In `tabular`, come and leave memory as CSV data.  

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

* an all-encompassing `InputStream;
* a `Path` on the file system;
* a in-memory `String` that for some (not so likely) reason you have at hand.

e.g.:

```
Table t = table().from(csv).at(Paths.get("src/test/resources/codes.txt"));
```

At this point, you haven't parsed anything yet. What you have is a streamed `Table` which you can materialise or otherwise consume.