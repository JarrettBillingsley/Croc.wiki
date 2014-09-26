# Lexical and Syntactic

These sections define how doc comments are processed during the lexical and syntactic phases of compilation.

## Lexical

Documentation comments are just normal comments, but they have special openings which signal to the compiler that they contain documentation. 

There are two kinds of doc comments: line comments and block comments. Line comments begin with a triple-slash:

```croc
/// This is a line doc comment.

//////////// So is this. All the extra slashes are ignored.

// This is just a regular comment. No docs here!
```

Note that extra slashes immediately following the opening triple-slash are ignored, meaning that the text of the second comment is simply "So is this. All the extra slashes are ignored."

Block comments begin with a slash and *two* stars (though the closing still uses a single star - it's still a normal comment):

```croc
/** This is a block comment. */

/***** Any extra stars at the ends are stripped out. *******/

/**
Block comments can of course span lines.
*/

/****************************************
 * Interestingly enough, you can put
 * a star at the beginning of each line,
 * and they will be stripped out too.
 ****************************************/
```

Similarly to line comments, extra stars immediately following the opening or immediately preceding the closing are stripped, meaning the second comment is just "Any extra stars at the ends are stripped out."

The last comment shows an interesting feature: if a block comment spans several lines, each of which begins with some whitespace and a single star, the preceding star will be stripped out. This means the last comment's text is something like:

```
 Interestingly enough, you can put
 a star at the beginning of each line,
 and they will be stripped out too.
```

You'll notice the extra beginning and ending stars have also been stripped, as per the last rule.

It is an error to have multiple doc comments in a row. So:

```croc
/// This...
/// ...is bad.
```

Is illegal. It doesn't matter what kind of doc comments you use or how you mix them; multiple doc comments in a row are always illegal.

## Syntactic

There are two locations where doc comments can appear: immediately preceding a declaration, or after the final token in a declaration but on the same line. Declarations cover variable, function, class, and namespace declarations, as well as fields and methods inside classes and namespaces. Additionally modules can be documented by placing doc comments before the `module` statement (but of course it's impossible to place a comment after the end of the module). Lastly, doc comments only work at top level, inside class and namespace declarations, and inside anonymous blocks at top level; they do not work inside function bodies. 

Here are some example comment placements:

```croc
/// These are comments for the module itself. This is the dumbest module.
module dumb

local z /// Docs for z - after last token
local w; /// Even if you put a semicolon, these are still w's docs

/// Docs for x and y (doc table is attached to x and dittoed to y)
global x, y = 1, 2

/// C's docs!
class C
{
	/// Yup, you can document fields too.
	a = 4

	/// And methods.
	this(a) :a = a
}

{
	/// This is still documented: in an anonymous block!
	local foob
}

function foo()
{
	/// This isn't interpreted as a doc comment.
	local x
	writeln("fooooooooo")
} /// Sneaky docs for foo.. why would you do this?
```

There's one restriction on where you can place doc comments: you can't put them both before *and* after a declaration, like so:

```croc
/// This is...
local o_o = 0_0 /// ... bad. O_O
```

This is an extension of the rule that disallows multiple doc comments in a row. 

### Dittoing

In the previous large example, notice what it says in the docs for `x` and `y`. When documenting variable declarations that declare multiple variables, the docs will only be attached to the first variable in the declaration, and will be "dittoed" to the rest. So what's dittoing?

Sometimes you'll want multiple declarations to share documentation, for instance a set of related variables or a family of functions. In this case, you can put a doc comment on the second, third etc. items, where the doc string consists of nothing but "ditto", in lowercase (whitespace doesn't matter).

```croc
/// Docs for foo and bar.
function foo() {}

/// ditto
function bar() {}
```

In this case both foo and bar will share the doc comment that was put on foo. You can ditto any number of declarations in a row.

As has already been mentioned, when you write a multi-variable declaration, it's as if you've declared them individually and dittoed the docs:

```croc
/// Docs for all the variables!
local x, y, z = 1, 2, 3

// Same as doing...

/// Docs for all the variables!
local x = 1
local y = 2 /// ditto
local z = 3 /// ditto
```

There are three constraints for dittoing:

 1. You cannot put a ditto doc comment on the top-level declaration (that is, on the `module` declaration).
 2. There must be at least one documented item before the dittoed item in the current scope (that is, you cannot put a ditto on the first item in a scope).
 3. The item whose docs are being dittoed from must be of the same kind as this item (that is, you cannot ditto a function's comments onto a class, for instance).

Here's a small example showing where it is and isn't legal to ditto (and why):

```croc
// ILLEGAL -- top-level declaration
module dumb

// ILLEGAL -- first item in this scope, so no previous declaration to ditto from
local x

/// y's docs
local y

// LEGAL -- at least one previously-documented item in this scope (y), and it's the same kind (variable)
/// ditto
local z

// ILLEGAL -- previously documented item (z) is a variable, but this is a class
class C
{
	// ILLEGAL -- first item in this scope
	a

	/// b's docs
	b

	// LEGAL -- at least one previously-documented item in this scope(b), and it's the same kind (field)
	/// ditto
	c
}
```
