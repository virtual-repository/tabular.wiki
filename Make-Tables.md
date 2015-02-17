
Let's build some tables in Java, say as fixtures for tests.  

First, star-import all the statics in `Tables`:

```
import static api.tabular.Tables.*;
``` 

**hint**: configure `eclipse` to do that () as soon as you import a single static member (`Ctrl`+`Shift`+`M`). See how to [here](http://piotrnowicki.com/2012/04/content-assist-with-static-imports-in-eclipse/).

The fastest way to a table is this:

```
Table t = table($("c1","c2"), 
                $("v1","v2"), 
                $("v3","v4"), 
                ...); 
```

and that's a `2xN` table. `$` makes arrays, the first one is of columns, the others are the rows.  

For readability, you may like it more explicit:

```
t = cols("c1","c2")
         .row("1","2")
         .row("3","4")
         ...
         end();
```

or anything in between, adjust to desired strength:

```
t = table().with($("c1","c2"),
                 $("1","2")
                 $("3","4")
                 ...);

t = table().cols("c1","c2")
           .rows($("1","2"),
                 $("3","4")
                 ...);
```

In all cases, you always get back [materialised tables](Materialised-vs.-Streamed).