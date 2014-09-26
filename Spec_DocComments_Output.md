# Output

Once the doc comments have been processed into their internal representation, they can be output in different ways. 

## Decorator Generation

One possible use for documentation is to provide runtime-accessible help on program objects. The Croc standard library provides two functions to facilitate this: the `_doc_` decorator function which associates document tables with objects, and the `docsOf` function which gets an object's associated document table, if any. Both of these functions are defined in the [docs library](Stdlib_docs), though the `_doc_` function is also exported in the global namespace.

The Croc compiler can automatically attach `_doc_` decorators to declarations. Note that this should be an **option**: not all programs need or want runtime-accessible help, so the compiler should have an option controlling whether or not these decorators are generated.

Using the same code example [as in the previous section](Spec_DocComments_Building), let's see how the compiler creates decorators for the various declarations. 

```croc
@_doc_(__doctable) // Forward references to locals are allowed in module decorators
module dumb

local __doctable =
{
    .... // That huge ugly table from before
}

@_doc_(__doctable, 0)
function theBest(x)
{
    writefln("{} is the best.", x)
}

@_doc_(__doctable, 1)
class Spork
{
    numTines = 3

    @_doc_(__doctable, 1, 1)
    this(numTines: int)
        :numTines = numTines
}

@_doc_(__doctable, 1)
class Utensil { }
```

Here are the changes:

 * A hidden local `__doctable` has been created and holds the module's entire doc table. (In reality, it's not really named "`__doctable`"; it's named something that cannot be accessed by the Croc code at all.)
 * Almost every declaration that had a doc comment in the original source now has a `_doc_` decorator that passes the `__doctable` local as the first param, and then some integer indices (explained below).
 * Non-function class/namespace fields do not have decorators; their docs can only be accessed through the owner's `children` field.
 * Dittoed declarations will still get a decorator, it'll just point to the same doc table as the declaration that it dittoed from (compare Spork and Utensil above).

Decorators are only attached to module, function, class, and namespace declarations. Variable declarations and non-function class/namespace fields do not have decorators.

The indices in the `_doc_` decorators are indices into the `children` fields. Notice that the module's decorator has no indices; thus `__doctable` itself will be set as the module's doc table. `theBest` has an index of 0, which means its doc table resides at `__doctable.children[0]`; similarly `Spork`'s doc table is at `__doctable.children[1]`. Then `Spork.this` has two indices, which means it is two levels deep, at `__doctable.children[1].children[1]`. 

If there are already decorators on a declaration, the `_doc_` decorator will become the new first decorator, like so:

```croc
/// Blah!
@foo
function f(){}

// Becomes something like...

@_doc_(__doctable, 0)
@foo
function f(){}
```

This is how the reference compiler generates and associates doc tables with declarations. Other compilers are free to use any method as long as the resulting doc tables are the same.

## Raw Doc Table Output

One means of extracting the documentation is to have the compiler simply output the documentation table for the module in some way, such as by returning it to the host application or writing it to a file. In this way the documentation can then be further processed by some other program into a readable output format. 

As an example, the reference implementation allows users of the native API to set an option in the compiler which will make it return the root doc table when it compiles code. Furthermore the standalone interpreter can extract the documentation from a module and output it as a JSON file.

## Human-readable Documentation

Of course, when the documentation is in its internal representation, it's not terribly useful for people. It's a big mess of tables and arrays and string literals, and wouldn't look very nice dumped to the screen. Instead, doc comments and their internal representation are designed to be transformable into any kind of formatted human-readable output.

To this end the implementation may (read: is not required to) provide libraries to convert doc tables into a number of human-readable formats, such as (but not limited to) the console, HTML, LaTeX, and various wiki markup syntaxes. Of course there is a considerable amount of freedom in how these are implemented, what features they provide, what custom sections and text spans they support, and so on, so what kinds of processors are available and what they do is left up to the implementation (or to third-party libraries and programs).

TODO: link to the stdlib docs of the doc processors here.. once that library's written :P