# Markup

The contents of doc comments consist of a simple markup language. With this language you can identify certain sections of the comments, emphasize text, make lists, and so on.

All the markup commands begin with a backslash ('\'), so there's a need for an escaped backslash. To insert a backslash into your doc comments, just double up the backslash. There are also escaped versions of curly braces for some cases:

```croc
/**
Here's a Windows path: C:\\Users\\Derp\\

Here's some curly braces: { } \{ \}
*/
```

This will render as something like:

 Here's a Windows path: C:\Users\Derp\

 Here's some curly braces: { } { }

## Paragraphs and Sections

An important concept in the doc comment markup language is the concept of a **paragraph.** A paragraph is one or more lines of text with no blank lines between them. A new paragraph is started when a blank line occurs in the comment body. For example:

```croc
/**
    Paragraph one. This is the first paragraph. Blah blah blah. This
    is still the first paragraph even though it's on a new line.

    Now we're on paragraph two, because of the blank line above this
    one.
*/
local x

/// There can only ever be one paragraph in line comments!
local y
```

When processing doc comment text, the compiler converts all whitespace sequences (including newlines) into single spaces. Thus the first paragraph of the first comment above would be "Paragraph one. This is the first paragraph. Blah blah blah. This is still the first paragraph even though it's on a new line."

Closely related to the concept of a paragraph is the concept of a **section.** A section begins with a section markup command, and consists of one (zero?) or more paragraphs. Once a section command is issued, all paragraphs that follow belong to that section, up to the next section command (or the end of the comment). It is an error to issue the same section command more than once in a doc comment. Here's an example of a doc comment with two sections, one for authors and one for bugs:

```croc
/**
\authors
Albert Albertson

Grant Grantson

Trisha Trishason

\bugs Doesn't work right, ever. Surprising for a function with three authors.
*/
```

You can see that **section commands** appear at the beginning of a paragraph, and can have multiple paragraphs (the "authors" section above has three paragraphs, one for each name). You can also put text on the same line as a section command.

Section commands begin new paragraphs even if there is no blank line before them:

```croc
/**
\authors Me
\bugs    None, because I'm just that good
*/
```

Each of these sections consists of one paragraph.

There is one unnamed section, the **docs** section. The docs section is just the text from the beginning of the doc comment until the first section command (or the end of the comment, whichever comes first). It's a good idea to make the first paragraph of the docs section brief, so that it can be used as a "preview" for the full docs in the documentation output. For example:

```croc
/**
This function flarbles the snargleblorp. 

In order to do this, it goes into a much more detailed description that's
better left for the subsequent paragraphs of the documentation.

\authors Nobody!
*/
```

The first two paragraphs are the docs section.

Now that you know how paragraphs and sections work, let's look at what markup commands are available.

## Section commands

Section commands appear as the first lexical item in a paragraph. Section commands can begin new paragraphs without having a blank line before them. Section commands that aren't at the beginning of a line are an error (such as "`blah blah \authors blah blah`").

All sections are optional. You can use as many or as few sections as you like or need. There is no enforcement of section contents (e.g. you're free to use code snippets in any section, not just in the **`\examples`** section).

There are several standard section types predefined for you to use, but if you need to add your own sections (for instance, for passing extra information to the documentation generators, or simply for documentation that doesn't fit into any of the predefined sections), you can do so by using a section name that starts with an underscore ('_'), like so:

```croc
/**
\_standards This code conforms to ISO-2359898236.
*/
```

Standard doc generators will ignore these extra sections.

All section commands can be followed by an optional colon (':') which is ignored. This is just for personal preference. For example:

```croc
/// \authors Me, someone else

// or

/// \authors: Me, someone else
```

### \authors
Who worked on the code.

### \bugs
Bugs that need to be fixed.

### \copyright
If the code is copyrighted, who the copyright belongs to. Not the same as the license, see the **`\license`** section for that. You would probably use this in the module doc comment.

### \date
The initial date the code was written.

### \deprecated
Indicates that this thing is no longer supposed to be used. The reason for deprecation and planned schedule for removal can be put in this section.

### \examples
You can put code usage examples here.

### \history
The revision history of the code.

### \license
The usage license of the code. You would probably use this in the module doc comment.

### \notes
Any random notes you'd like to put.

### \see
You can list links to other related program objects here. 

### \since
The version or date at which this code became available.

### \todo
Notes about things that have to be done.

### \version
The current version of the code.

### \warnings
Caveats about using the code. May not be bugs, just important usage details.

## Function-specific Sections

These work just like regular section commands, except they are only valid in doc comments attached to functions.

### \param[name]
Documentation for the parameter named '`name`'. For instance:

```croc
/**
This is a dumb function.

\param[x]: The first parameter.
\param[y]: The second parameter.
*/

function dumb(x, y) = x + y
```

You can also attach documentation to the `this` parameter and variadic arguments:

```croc
/**
\param[this] is secret!
\param[vararg] should be a bunch of junk.
*/
function dumber(vararg) {}
```

### \returns
Documentation for the return value (or values) of a function. 

### \throws[type]
Indicates that this function can throw an exception of type '`type`', and documents the circumstances under which this can occur. Don't bother documenting `TypeException`s for invalid parameter types. That's just silly!

```croc
/**
Frobniculates frangibles.

\param[f] is the frangible to frobniculate.
\throws[ValueException] if f is marked as non-frobniculatable.
*/
function frob(f: Frangible) { ... }
```

## Text Span Commands

In addition to dividing docs into multiple sections, the doc markup language has limited facilities for text output formatting. These are meant to be a sort of common subset of text formatting commands available in most output formats (such as HTML, LaTeX, wiki markup syntaxes etc.). Because there are many possible output formats for the documentation, however, the exact rendering of the text may differ.

**Text span commands** are the first kind of formatting commands. They can be used anywhere inside any paragraph. They operate on a span of text which is delineated by open and close braces. Text span commands can be nested arbitrarily. Note that because the opening and closing braces are used to mark the beginning and end of the span, you can use the escaped form of these braces inside the text span. For example, using the **`\b`** (bold) command:

```croc
/**
I can make some text bold \b{by using the \\b command.}

I'll just \b{bold some stuff here including an open brace \{} and now we're
back to normal \b{oh wait back to bold \} and there was a closing brace} and normal again.
*/
```

This would render as something like:

 I can make some text bold **by using the \b command.**

 I'll just **bold some stuff here including an open brace {** and now we're back to normal **oh wait back to bold } and there was a closing brace** and normal again.

Text span commands may not cross paragraph boundaries; all text spans must end in the same paragraph in which they began. An example of a bad text span:

```croc
/**
\b{This is just...

ILLEGAL!}
*/
```

Just like you can have custom section commands, you can have custom text span commands as well, by starting the span command with an underscore:

```croc
/**
This is some \_weird{weird text}.
*/
```

Standard documentation generators will simply display the contents of these text spans as normal text; custom generators can, of course, do whatever they want to with it.

### \b
Renders text in a **boldface font**.

### \em
Emphasizes text (usually in an *italic font*).

### \link and \link[url]
Makes a hyperlink. The first form (with no '`url`' parameter) expects the text it covers to be either a URL-style link or the name of a program object. The second form expects one of those two things as the '`url`' parameter, and then allows you to use arbitrary text as the link. For instance:

```croc
/**
The Croc homepage is \link{http://www.croc-lang.org}.

You can search for stuff by going to \link[http://www.google.com]{Google}.

Also be sure to look at the \link[string.StringBuffer]{StringBuffer class}.
*/ 
```

This might render as something like:

 The Croc homepage is http://www.croc-lang.org.

 You can search for stuff by going to [Google](http://www.google.com).

 Also be sure to look at the [StringBuffer class](StdLib_BaseLib#StringBuffer).

Exactly how program object links are actually linked to the correct location depends on the documentation generator being used.

### \s
Renders text with a ~~strikethrough~~.

### \sub
Renders text in <sub>subscript</sub>.

### \sup
Renders text in <sup>superscript</sup>.

### \tt
Renders text in a `monospace (teletype) font`.

### \u
Renders text with an <u>underline</u>.

## Structural Commands

These are the other kind of formatting commands. Instead of just affecting the rendering of spans of text, these commands affect text structuring as a whole. When you use a text structuring command, it affects the processing of the next several lines of comments, until an ending command is used.

Each structural command **must** appear on a line of its own, with no text before or after it.

### Code Snippets

Code snippets are started with the **`\code`** or **`\code[language]`** commands and are ended with the **`\endcode`** command.

These commands let you insert snippets of preformatted code into doc comments, such as to give usage examples or to illustrate caveats. When you use **`\code`** without any parameter, the code snippet will be assumed to be Croc code. You can specify which language the code is with the **`\code[language]`** form. The valid language names are the "short names" given in [this list of Pygments lexers](http://pygments.org/docs/lexers/). (TODO: or..?) Note that the language of the snippet is just used as a hint as to how it should be displayed; the actual documentation output may or may not use syntax highlighting. An example:

```croc
/**
\examples:
To use \tt{derpfunc}, do this:

\code
local x, y = derpfunc("hello")
\endcode

This is far better than how it'd look in PHP:

\code[php]
$$$x, $$$$$$$$$$$$$y = $$$$$$$$ => $$$$$$$$$$$$[] = $$ . $$$$$$
\endcode
*/
```

This might render as:

 To use `derpfunc`, do this:

```croc
local x, y = derpfunc("hello")
```

 This is far better than how it'd look in PHP:

```php
$$$x, $$$$$$$$$$$$$y = $$$$$$$$ => $$$$$$$$$$$$[] = $$ . $$$$$$
```

### Verbatim Text

Verbatim text is started with the **`\verbatim`** command and ended with the **`\endverbatim`** command. Similar to **`\code`**, but for arbitrary preformatted text that isn't meant to be source code. This:

```croc
/**
\verbatim
This is some preformatted text!
This line is broken
  in two with some odd spacing.
\endverbatim
*/
```

Might produce:

```
This is some preformatted text!
This line is broken
  in two with some odd spacing.
```

You can also optionally specify a verbatim type, similar to how you can specify the language for code snippets:

```croc
/**
\verbatim[extra]
This is something weird??!??
\endverbatim
*/
```

The verbatim type is entirely for use by your own custom doc outputters. You might use it for things like embedding diagram descriptions, or executing external commands, or whatever you can think of!

### Lists

There are three types of lists: bulleted (**`\blist`**), numbered (**`\nlist`**), and definition (**`\dlist`**). All three kinds of lists are ended with the **`\endlist`** command. Inside lists, the only valid things are list items (**`\li`**) and other lists. Lists can be nested arbitrarily. Lists must have at least one item. 

**Bulleted lists** are lists in which each list item begins with a bullet (a small symbol). They're good for listing items that have no particular order. 

**Numbered lists** are lists in which each list item begins with a number, capital or lowercase letter, or capital or lowercase Roman numeral, and are therefore used for listing items that have a specified order. There is a default order for these, or you can explicitly specify which kind of symbol to use with the **`\nlist[type]`** form.

**Definition lists** are used for defining terms, like in a glossary.

Examples of each kind of list are given in the following sections.

### \li
Starts a new list item. This works like a section command, but it's only valid inside of **`\blist`** and **`\nlist`** environments (**`\dlist`** uses the other form of **`\li`** listed below). Each list item can have multiple paragraphs of text. You can interleave list items and sub-lists freely inside a list environment. 

Here's an example bulleted list:

```croc
/**
\blist
    \li One item.
    \li Another item.
    \blist
        \li Sub-item of "Another item."
        \li Another sub-item.
    \endlist
    \li A third item!
\endlist
*/
```

This might render as:

 * One item.
 * Another item.
   * Sub-item of "Another item."
   * Another sub-item.
 * A third item!

Now for an example of a numbered list. By default, the outermost level uses "1, 2, 3.." as the list item names, the second level uses "a, b, c...", the third "i, ii, iii...", the fourth "A, B, C..." and the fifth "I, II, III". Beyond five levels it loops. You can explicitly specify which kind of item names to use by using the **`\nlist[type]`** form, where '`type`' is one of "`1, a, i, A, I`". For example:

```croc
\nlist
    \li Number one!
    \li Number two!
    \nlist
        \li Sub-item that SHOULD have a. but GitHub sucks.
    \endlist
\endlist

\nlist[I]
    \li This list uses capital Roman numerals.
    \li See?
    \nlist[A]
        \li A sub-list that should have capital letters, but GitHub...
    \endlist
\endlist
```

This might render as:

<ol type='1'>
<li>Number one!</li>
<li>Number two!
    <ol type='a'>
        <li>Sub-item that SHOULD have a. but GitHub sucks.</li>
    </ol></li>
</ol>

<ol type='I'>
<li>This list uses capital Roman Numerals.</li>
<li>See?
    <ol type='A'>
        <li>A sub-list that should have capital letters, but GitHub...</li>
    </ol></li>
</ol>

### \li{term}
This form of **`\li`** is used inside of definition list (**`\dlist`**) environments. The '`term`' is the term being defined, and the text after it is the definition. The '`term`' text works like a text span command, i.e. you can nest other text span commands inside it. For example:

```croc
\dlist
    \li{EnumValue.One} The first enum value.
    \li{\b{EnumValue.Two}} The second enum value.
    \li{\b{\em{EnumValue.FileNotFound}}} ...what?
\endlist
```

Might render as:

<dl>
    <dt>EnumValue.One</dt>
    <dd>The first enum value.</dd>

    <dt>**EnumValue.Two**</dt>
    <dd>The second enum value.</dd>

    <dt>***EnumValue.FileNotFound***</dt>
    <dd>...what?</dd>
</dl>

### Tables
You can make (simple) tables with **`\table`** and **`\endtable`**. Inside a table there must be at least one **`\row`** command. In each row there must be at least one **`\cell`** command. The **`\cell`** command works like a section command and each cell can have multiple paragraphs.

There is no support for cells that span multiple rows/columns. There is also no support for nesting tables. The number of columns in the table is simply determined by the row with the most number of cells. Any unspecified cells (i.e. a row that only specifies three cells when the table is four columns wide) are left blank. Here's an example:

```croc
/**
\table
    \row
        \cell \b{Name}
        \cell \b{Age}
        \cell \b{Profession}
    \row
        \cell John
        \cell 23
        \cell Baker
    \row
        \cell Amy
        \cell 18
        \cell Annoying the hell out of Sonic fans
    \row
        \cell Skeleton Harvester
        \cell ?
        \cell Harvesting skeletons
    \row
        \cell Empty Cells
\endtable
*/
```

This might render as:

| **Name** | **Age** | **Profession** |
|----------|---------|----------------|
| John | 23 | Baker |
| Amy | 18 | Annoying the hell out of Sonic fans |
| Skeleton Harvester | ? | Harvesting skeletons |
| Empty Cells |   |   |
