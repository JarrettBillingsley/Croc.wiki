# Building Doc Tables

Now that we know about doc tables, we can see how the compiler builds them up from the code. Here is a small code sample:

```croc
/// Still a dumb module.
module dumb

/// This is the best function.
function theBest(x)
{
    writefln("{} is the best.", x)
}

/// Now for a class.
class Spork
{
    numTines = 3 /// Fairly typical.

    /// Create a new Spork.
    this(numTines: int)
        :numTines = numTines
}

/// ditto
class Utensil { }
```

And here is the resulting full doc table for the entire module:

```croc
{
    file = "dumb.croc" line = 2 kind = "module" name = "dumb"
    docs = [["Still a dumb module."]]
    children =
    [{
        file = "dumb.croc" line = 5 protection = "global" kind = "function" name = "theBest"
        docs = [["This is the best function."]]
        params =
        [{
            file = "dumb.croc" line = 5 kind = "parameter" name = "x"
            docs = [[""]]
            type = "any"
        }]
    },
    {
        file = "dumb.croc" line = 11 protection = "global" kind = "class" name = "Spork"
        docs = [["Now for a class."]]
        children =
        [{
            file = "dumb.croc" line = 13 kind = "field" name = "numTines"
            docs = [["Fairly typical."]]
            value = "3"
        },
        {
            file = "dumb.croc" line = 16 kind = "function" name = "constructor"
            docs = [["Create a new Spork."]]
            params =
            [{
                file = "dumb.croc" line = 16 kind = "parameter" name = "numTines"
                docs = [[""]]
                type = "int"
            }]
        }]
        dittos =
        [{
            file = "dumb.croc" line = 23 protection = "global" kind = "class" name = "Utensil"
            docs = [["ditto"]]
        }]
    }]
}
```

Since you know what each kind of doc table means, how this table is built up should be fairly obvious: a table is created for the module itself. Then each declaration in the module is visited in turn, has its documentation table generated, and that table is added to the end of the module's `children` array. The same process is used for the fields of classes and namespaces, and for the parameters of functions.