# Internal Representation

The doc comments are attached to their declarations during parsing, so once parsing is complete, we can extract them from the AST along with information about the declarations they document. Before we quite talk about that though, let's first talk about how the documentation text is actually parsed and how the parsed text is represented internally.

## Paragraph Representation

Paragraphs are represented in a form similar to S-expressions from languages like Lisp. Each paragraph in the source text is represented with a Croc array of one or more **paragraph elements.** A paragraph element is either a string or an array. The sub-arrays have a string "tag" as their first item, and one or more additional items after the tag (which may be strings, or paragraph elements, depending on the array's tag). In this way text span and structural commands can be represented simply and naturally.

If this isn't making sense (or even if it is), let's look at some examples of comment text and how it would be represented.

```croc
/**
    This is a normal paragraph. It has
    two lines.
*/

// becomes

["This is a normal paragraph. It has two lines."]
```

Here you can see how all the extra whitespace at the ends of the lines has been stripped and the lines have been joined with a space between them, as was mentioned earlier.

Now for a more complicated example.

```croc
/**
This is a paragraph with some \b{text spans}. I can
even \em{nest \b{spans}}.
*/

// becomes

["This is a paragraph with some ", ["b", "text spans"],
". I can even ", ["em", "nest ", ["b", "spans"]], "."]
```

Now you can see how one paragraph is made of multiple elements. Plain (unspanned) text is represented as strings, and a text span is represented as an array. Nested spans become nested arrays. Simple!

How about structural commands? Very similar.

```croc
/**
\blist
    \li Item one.
    \li Item two.
\endlist
*/

// becomes

[["blist", [["Item one."]], [["Item two."]]]]
```

Now it's looking a bit more complicated, but it's not. The outermost array is the containing paragraph, and the array inside that is the bulleted list (as indicated by its first element being `"blist"`), very similar to a text span command appearing inside a paragraph. The items of the `"blist"` array are arrays of paragraphs, one array of paragraphs for each bullet point. 

Following is the description of the array structures for the text span and structural commands.

### Text Spans

Most of the text spans have an identical structure: a string tag as the first item identifying the span type, followed by one or more paragraph elements. The following text span commands all follow this structure:

 * **`\b`**
 * **`\em`**
 * **`\s`**
 * **`\sub`**
 * **`\sup`**
 * **`\tt`**
 * **`\u`**
 * Custom text spans such as `"\_weird{weird text}"`; this becomes `["_weird", "weird text"]`

The **`\link`** span is almost the same, though it has an extra item after the tag which is the URL. For example:

```croc
/**
\link{http://www.google.com}

\link[http://www.google.com]{with text}
*/

// become, respectively
["link", "http://www.google.com", "http://www.google.com"]

["link", "http://www.google.com", "with text"]
```

You'll see that the first form uses the contents as both the URL and the text.

### Code and Verbatim

**`\code`** and **`\verbatim`** arrays are simple: the text inside the code or verbatim section is simply gathered into a single string which becomes the final item of the array. Both **`\code`** and **`\verbatim`** arrays have the same structure:

```croc
/**
\code
    local x = 5
\endcode

\verbatim
This is the textiest text that
ever texted.
\endverbatim
*/

// become, respectively:

["code", "croc", "    local x = 5"]

["verbatim", "", "This is the textiest text that\never texted."]
```

Note that the **`\code`** array has `"croc"` as its language, as that's the default, and the **`\verbatim`** array has `""` as its type, which is the default for verbatim blocks without types. In both kinds, ALL whitespace in the text is preserved exactly, **including indentation**. Notice in the **`\verbatim`** array the newline in the original comment is preserved.

### Bulleted/Numbered Lists

**`\blist`** and **`\nlist`** arrays are very similar. Each of the list items becomes an array of paragraphs. Embedded lists are embedded within their own paragraphs. For instance:

```croc
/**
\blist
    \li Foo

    Foo is fooy.
    \li Bar
    \blist
        \li And maybe Baz.
    \endlist
\endlist
*/

// becomes

["blist",
    [
        ["Foo"],
        ["Foo is fooy."]
    ],
    [
        ["Bar"],
        [["blist",
            ["And maybe Baz."]
        ]]
    ]
]
```

You'll notice the nested list is inside of its own paragraph, inside the second bullet point's list of paragraphs.

Numbered lists work identically, except they have an additional item after the tag that indicates what kind of numbering the list uses:

```croc
/**
\nlist
    \li First!
    \li Second!
\endlist
*/

// becomes

["nlist", "1",
    [["First!"]],
    [["Second!"]]
]
```

The numbering type will be one of "1" (numbers), "a" (lowercase letters), "i" (lowercase Roman numerals), "A" (uppercase letters), or "I" (uppercase Roman numerals).

### Definition Lists

Definition lists are similar to bulleted/numbered lists, but with one slight difference. Each list item is an array with defined term as the first paragraph, and the definition paragraphs follow. For instance:

```croc
/**
\dlist
    \li[\b{Apples}] are fruit.

    Don't confuse them with pears.
    \li[\b{Bananas}] are also fruit.
\endlist
*/

// becomes

["dlist"
    [
        [["b", "Apples"]],
        ["are fruit."],
        ["Don't confuse them with pears."]
    ],
    [
        [["b", "Bananas"]],
        ["are also fruit."]
    ]
]
```

Notice that in each list item's array, the first item is a paragraph containing the defined term. Structurally this is the same as bulleted/numbered lists but semantically it's a bit different.

### Tables

Tables are pretty simple, just.. a bit deeply nested. A **`\table`** array is just an array of one or more rows. Each row is an array of one or more cells. Each cell is an array of one or more paragraphs. All rows will have the same number of cells in them, and as described earlier, any cells that weren't specified will be empty (one paragraph containing an empty string). For example:

```croc
/**
\table
    \row
        \cell First cell.
        
        Another paragraph!
        \cell Second cell.
    \row
        \cell Only cell on this row.
\endtable
*/

// becomes

["table",
    [
        [
            ["First cell."],
            ["Another paragraph!"]
        ],
        [
            ["Second cell."]
        ]
    ],
    [
        [
            ["Only cell on this row."]
        ],
        [
            [""]
        ]
    ]
]
```

Two rows, each row has two cells, and each cell can have multiple paragraphs. Not too scary.

## Doc Tables

Alright, so now that we know how the *text* of the doc comments is represented, what about the doc comments themselves? The answer is that each doc comment is turned into a **doc table.**

Each declaration that has a doc comment on it gets its own doc table. These doc tables form a hierarchy. The module doc table is at the root, and all the top-level declarations within are its children. Class and namespace declarations have children too: the fields and methods declared within them. Lastly, functions have children, their parameters.

Note in the previous paragraph the wording "each declaration *that has a doc comment.*" Declarations that do not have doc comments do not get doc tables and will be invisible in the output documentation. You can force a declaration to appear in the output by putting even an empty doc comment on it.

### Required Fields

Every doc table has five fields which will **always** exist:

| **Name** | **Type** | **Description** |
|----------|----------|-----------------|
| **`file`** | string | The name of the file that this declaration occurs in. Might be used for creating source references. For dynamically compiled code that wasn't declared in a module, this name is whatever was passed to the compiler as the source name. |
| **`line`** | int | The source line on which this declaration occurs. Again might be used for source references. The standard library uses the convention that a line of 0 means that the line is meaningless and can be ignored (such as in native libraries). |
| **`kind`** | string | This indicates what kind of declaration it is. Valid kinds are described in the next section. |
| **`name`** | string | The name of the documented item. Not fully-qualified (like "foo.C.x"), just the single name of the item (like "x"). |
| **`docs`** | plist | The processed documentation of the implicit **`docs`** section; that is, the paragraphs that are outside any doc sections. If no docs are given, this will be an empty paragraph (`[[""]]`). |

**TODO:** possibly add a "parent" field so it's possible to come up with FQNs just from a child table?

You'll notice that the **`docs`** field is of type **`plist`** -- this is short for "paragraph list" and simply means an array of paragraphs. Arrays of paragraphs show up all over, so I just call them `plist`s for short.

### Optional Fields

In addition to these five required fields, there are several optional fields that all kinds of doc table can have. Each section of docs (if you remember the [section names](Spec_DocComments_Markup#section-commands)) gets its own member in the doc table, and they all have the type `plist`, just like `docs`. So for example:

```croc
/**
This is the docs section.
\authors: This is the authors section.
*/

// becomes:

{
    file = "..." line = ... kind = "..." name = "..."
    docs = [["This is the docs section."]]
    authors = [["This is the authors section"]]
}
```

`authors` gets its own member. The same holds for all the for all of the standard sections: `authors`, `bugs`, `copyright`, `date`, `deprecated`, `examples`, `history`, `license`, `notes`, `returns`, `see`, `since`, `todo`, `version`, and `warnings`.

Note however that the function-specific sections (`param`, `returns`, and `throws`) are handled a little differently. These are documented below in the function doc table spec.

If you used any custom section names (those that start with an underscore such as **`\_standards`**), they will all end up inside a member called **`custom`**, which is a table which holds the custom sections, **without** the underscores. This is so that the names of custom sections won't clash with the names of the standard doc table members. For example:

```croc
/**
\_standards Conforms to ISO-2359823.
\_cereals Accepts Fiber Bran Flakes and Sugary Choco-bombs.
*/

// becomes

{
    file = "..." line = ... kind = "..." name = "..."
    docs = [[""]]
    custom =
    {
        standards = [["Conforms to ISO-2359823."]]
        cereals = [["Accepts Fiber Bran Flakes and Sugary Choco-bombs."]]
    }
}
```

Note that in the `custom` table, the underscores on the custom section names are gone.

There is one final optional field that all doc tables can have, called **`dittos`**. If it exists, `dittos` is an array of doc tables, one for each declaration that dittoed from the one that corresponds to the owning doc table. So in the following code:

```croc
local a /// boop doop
local b /// ditto
local c /// ditto
```

`a`'s doctable would have a `dittos` field holding an array of two elements; they would be the doc tables for `b` and `c`. `b` and `c` would NOT have doctables in the enclosing doctable's `children` list.

### Kinds and Kind-specific Fields

These are the valid kinds of doc tables and what they correspond to. More detailed documentation is in the following sections.

| **Kind** | **Description** |
|----------|-----------------|
| "module" | The top-level namespace of a module, or a dummy base table for dynamically compiled code that wasn't declared in a module. |
| "function" | A function, either defined at top level or inside a class or namespace. |
| "parameter" | A function parameter. |
| "class" | A class declaration. |
| "namespace" | A namespace declaration. |
| "field" | A non-function field inside a class or namespace. |
| "variable" | A variable declaration. |

There are some kind-specific fields which may always be present or may be optional depending on the kind. The fields, their types, and which kinds they may appear in are as follows:

| **Name** | **Type** | **`"module"`** | **`"function"`** | **`"parameter"`** | **`"class"`** | **`"namespace"`** | **`"field"`** | **`"variable"`** |
|----------|----------|----------------|------------------|-------------------|---------------|-------------------|---------------|------------------|
| **`base`** | string |   |   |   | *OPT* | *OPT* |   |   |
| **`children`** | array of doctables | **YES** |   |   | **YES** | **YES** |   |   |
| **`params`** | array of doctables |   | **YES** |   |   |   |   |   |
| **`protection`** | string |   | *OPT* |   | **YES** | **YES** |   | **YES** |
| **`returns`** | plist |   | *OPT* |   |   |   |   |   |
| **`throws`** | [#function see below] |   | *OPT* |   |   |   |   |   |
| **`type`** | string |   |   | **YES** |   |   |   |   |
| **`value`** | string |   |   | *OPT* |   |   | *OPT* | *OPT* |

More specific documentation about each kind of doc table and what these kind-specific fields mean follows. 

#### "module"

This kind has one required extra field, `children`, which is an array of doc tables, one for each documented declaration at top-level in the module, in the same order they appear lexically. 

If the `module` statement did not have any doc comments, or if this is a "fake" module for dynamically loaded code, the `docs` field will contain `[[""]]`.

#### "function"

This kind has one extra field which always exists, `params`, which is an array of parameter doc tables. If any `\param` sections were used in the function's doc comment to document parameters, the contents of those sections will be set as the `docs` members of each parameter in `params`. For instance:

```croc
/**
\param[x] This is x.

More description for x.

\param[y] This is y!
*/
function sponge(x, y) { ... }

// its params array would be:

[
    {
        file = "..." line = ... kind = "parameter" name = "x"
        docs = [["This is x."], ["More description for x."]]
    },
    {
        file = "..." line = ... kind = "parameter" name = "y"
        docs = [["This is y!"]]
    }
]
```

If the function has a type constraint (other than "any") on the `this` parameter, the `this` parameter will appear as the first parameter item in the `params` array. Otherwise it will be elided.

If the function is variadic, the last item in the params array will have the name "vararg" and have the type "vararg".

The `params` array can have 0 elements if the function has no parameters, is not variadic, and has no type constraint on `this`.

If the function was defined at top-level, it will also have a `protection` field, which is a string containing either "local" or "global", indicating whether the function was declared as a local or a global. Functions declared as methods of classes or namespaces do not have the `protection` field.

If there was a `\returns` section in the function's doc comment, it will have a `returns` member which is a `plist`, like any of the other standard sections (`authors`, `bugs` etc.).

Finally, if there were any `\throws` sections in the function's doc comment, it will have a `throws` member. This member is an array with one item for each `\throws` section. Each item is an array containing the exception type as a string as the first item, and the contents of the `\throws` section as paragraphs after it. For example:

```croc
/**
\throws[ValueException] when it's feeling sad.
\throws[RangeException] when it's feeling particularly malicious.

Or maybe when it's really sad. I don't know.
*/

// the throws array would be

[
    [
        "ValueException",
        ["when it's feeling sad."]
    ],
    [
        "RangeException",
        ["when it's feeling particularly malicious."],
        ["Or maybe when it's really sad. I don't know."]
    ],
]
```

#### "parameter"

This kind of doctable only appears in the `params` array of function doctables. 

For `this` parameters and normal parameters, the required `type` field contains a string representation of the typemask of the parameter, or "any" if none was given. As explained above, for vararg parameters, both the name and the type will be "vararg".

Optionally, if the parameter has a default value, it will have a `value` field which contains a string representation of the default value.

As explained above, the `docs` field will be filled in if there were any `\param` sections in the function's doc comment for this parameter.

#### "class"

This kind has three extra fields: `protection`, `children`, and optionally `base`. 

`protection` is a string containing either "local" or "global" indicating whether the class was declared local or global. This is always present, even if the class was not explicitly declared local or global (the default at module level is global).

`children` is an array of the doc tables of the documented fields and methods defined within the class, in the order in which they were defined, just like in "module" doc tables.

`base` is optional and is a string representation of the base class (such as "Base" in "`class Derived : Base`"). If the class has no base, then this field will not exist.

#### "namespace"

Just about the same as class doc tables: `protection` and `children` are the same. `base` is also optional and will only appear if the namespace was given a base namespace (such as in "`namespace N : M`").

#### "field"

This is used for *non-function* fields of both classes and namespaces. It has one optional extra field, `value`, which is the string representation of the field's initializer. If no initializer is given, the `value` field will not exist.

#### "variable"

This kind has two fields: `protection` and optionally `value`.

`protection` is a string containing either "local" or "global" indicating whether the variable declaration was local or global. 

The optional `value` is the string representation of the declaration's initializer. If no initializer is given, the `value` field will not exist.

Note that in the case of variable declarations that declare multiple variables, the initializer will be split up so that each variable gets its own. For instance, the following declaration:

```croc
/// Docs!
local x, y = 2, 3
```

Would generate the following doc table:

```croc
{
    file = "..." line = ... kind = "variable" name = "x"
    docs = [["Docs!"]]
    protection = "local"
    value = "2"

    dittos =
    [
        {
            file = "..." line = ... kind = "variable" name = "y"
            docs = [["ditto"]]
            protection = "local"
            value = "3"
        }
    ]
}
```