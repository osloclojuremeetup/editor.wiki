# Welcome to the editor wiki!

## The data structure

So, the aim here is to just make a quick outline of how this thing works.
First of all, the state of the editor is kept in a clojure `atom` called, well, `state`.

The state is represented as a standard Clojure map, containing a `:buffer`, which represents the 
file to be edited, and a `:cursor` which is a map containing `:x` and `:y`. The buffer is simply a `vector`, 
one element for each line. So a perfectly valid state would look something like:

```clojure
{:buffer ["line one" "line two" "line three"]
 :cursor {:x 1 :y 2}}
```

