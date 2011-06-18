# The Croc Programming Language

## What's Croc?

Croc is a small, dynamically-typed language most closely related to Lua, with C-style syntax. Its semantics are borrowed mainly from Lua, D, Squirrel, and Io, though many other languages served as inspirations. It aims to be somewhat unique among dynamically-typed languages by making it as difficult as possible for you, the programmer, to make mistakes. It also tries to be fast and to make memory allocation the exception rather than the norm. Lastly, it is meant to be a language that is perfectly capable on its own, but which can be seamlessly integrated into and/or extended by a host language.

It used to be called [MiniD](http://www.dsource.org/projects/minid/).

It was conceived, written, and is maintained by Jarrett Billingsley.

## Announcements and Communication

If you have a suggestion or bug report, please use the "New Ticket" button at the top right.

## Language Documentation

Croc as a language is not tied to any specific implementation.  The reference implementation is written in C++ with a C interface, but anyone is free to implement the language any way they choose.

 * [[Introduction|Introduction]]
 * Croc Specification
   * [[Compilation|LanguageSpec-Compilation]] - Describes the process of compiling source text into an executable form.
   * [[Execution|LanguageSpec-Execution]] - How the compiled Croc code is actually run.
   * [[Lexical|LanguageSpec-Lexical]] - The very basic textual bits that the language is made up of.
   * [[Expressions|LanguageSpec-Expressions]] - The algebraic language syntax of Croc.
   * [[Statements|LanguageSpec-Statements]] - Various language constructs.
   * [[Types|LanguageSpec-Types]] - A description of the various data types in Croc.
   * [[Declarations|LanguageSpec-Decls]] - How one declares and initializes variables.
   * [[Functions|LanguageSpec-Functions]] - How to declare functions and what they can do.
   * [[Classes|LanguageSpec-Classes]] - The object-oriented aspects of Croc.
   * [[Modules|LanguageSpec-Modules]] - The largest blocks of organization in Croc, and how to work with them.
   * [[Metamethods|LanguageSpec-Metamethods]] - How to customize the behavior of objects and perform operator overloading.
   * [[Grammar|LanguageSpec-CrocGrammar]] - The (mostly-correct) EBNF grammar for Croc.
 * [[Standard Library|StdLib-Intro]] - A library of common operations that accompanies Croc.
   * [[Base Library|StdLib-BaseLib]] - A set of simple/common functionality that doesn't fit anywhere else.
     * [[Modules Library|StdLib-ModuleLib]] - A subset of the base library that holds the functions and structures necessary for the Croc module system.
     * [[Thread Library|StdLib-ThreadLib]] - A subset of the base library that has to do with threading and thread objects.
     * [[GC Library|StdLib-GcLib]] - A subset of the base library that lets you query and control the garbage collector.
   * [[Array Library|StdLib-ArrayLib]] - A library of common array functions.
   * [[Character Library|StdLib-CharLib]] - Character classification and modification.
   * [[Debug Library|StdLib-DebugLib]] - Functions for getting debugging info from within Croc.
   * [[Hash Library|StdLib-HashLib]] - Operations that are mostly applicable to both hash types: tables and namespaces.
   * [[IO Library|StdLib-IOLib]] - File system manipulations and file access.
   * [[Math Library|StdLib-MathLib]] - Regular old math functions.
   * [[OS Library|StdLib-OSLib]] - Access to some lower-level OS functionality, like spawning processes.
   * [[RegExp Library|StdLib-RegExp]] - String manipulation and matching with regular expressions.
   * [[Stream Library|StdLib-StreamLib]] - Classes for performing streamed input and output.
   * [[String Library|StdLib-StringLib]] - Functions for manipulating strings.
   * [[Time Library|StdLib-TimeLib]] - For timing things and getting the system time.

## Language Tutorial

This is an informal introduction to the language, bit by bit.  It assumes that you already know a good bit about programming and are comfortable using command-line programs.

 * [[Getting Started|Lang-GettingStarted]] - Obligatory programs and such.
 * [[Types|Lang-Types]] - Many of the Croc types and what you can do with them.
 * [[Expressions|Lang-Expressions]] - The various value-yielding language constructs.
 * [[Statements|Lang-Statements]] - Control flow, assignment, and variable declarations.
 * [[Functions|Lang-Functions]] - Breaking up your program into individual reusable bits.
 * [[Classes|Lang-Classes]] - Defining your own types.
 * [[Metamethods|Lang-Metamethods]] - Making your types work like built-in types.
 * [[Exceptions|Lang-Exceptions]] - How Croc handles errors - neatly.
 * [[Modules|Lang-Modules]] - Organizing larger programs.
 * [[Coroutines|Lang-Coroutines]] - Fun with collaborative multithreading!
 * [[Decorators|Lang-Decorators]] - A simple but flexible way to customize declarations.
 * [[Advanced Topics|Lang-Advanced]] - Weak references, custom module loaders, iteration fun, applications...
 * [[Standard Library|Lang-Stdlib]] - A broad overview of some of the more important parts of the standard library.

## Cookbook

This should hopefully be a repository of small snippets of code and design patterns, organized by "how do I...?" sort of questions.  Choose a category to see what snippets are available for that area of the language.

 * [[Metaprogramming|Cookbook-Metaprogramming]] - How your programs can find things out about themselves and generate new code
 * [[Classes|Cookbook-Classes]] - Tips on using classes, instances, object-oriented stuff
 * [[Coroutines|Cookbook-Coroutines]] - Using coroutines for fun and profit
 * [[Syntactic Sugar|Cookbook-Sugar]] - Various bits of sugar and shortcuts you can use to make your code terser

## Library Documentation

This is the documentation for the reference library implementation of Croc.

>**Installation**
>**For instructions on installing Croc, [[follow this link|Installation]].**

The Croc Library Reference follows:

 * [[Compilation Options|API-CompilationOptions]] - Customize your build of Croc for different restrictions and capabilities.
 * [croc.alloc](http://jarrettbillingsley.github.com/Croc/docs/croc.alloc.html) - No real public interface, but it does define and explain the memory allocation function type that Croc uses to perform all its memory allocation.  See Croc.api for where it's used.
 * [croc.api](http://jarrettbillingsley.github.com/Croc/docs/croc.api.html) - The main file you should import when using Croc, this defines a few core functions and publicly imports most of the rest of the public API.
 * [croc.ast](http://jarrettbillingsley.github.com/Croc/docs/croc.ast.html) - This module holds the definitions of all the abstract syntax tree (AST) nodes used by the Croc compiler.  When the compiler gets the ability to provide you with an AST of some code, you'll be able to access all the members of these nodes.
 * [croc.bind](http://jarrettbillingsley.github.com/Croc/docs/croc.bind.html) - The binding library, which allows you to quickly exposts native D types and functions to Croc **(not complete yet)**.
 * [croc.commandline](http://jarrettbillingsley.github.com/Croc/docs/croc.commandline.html) - A Croc command-line interpreter which contains all the logic needed to embed a simple CLI in your app.  MDCL basically just wraps this.
 * [croc.compiler](http://jarrettbillingsley.github.com/Croc/docs/croc.compiler.html) - This module holds the public interface to the compiler.  Most of the time you won't need to deal with this.
 * [croc.ex](http://jarrettbillingsley.github.com/Croc/docs/croc.ex.html) - The "extension" library, a collection of non-essential but useful functionality to automate many common native API tasks such as building strings, checking parameters, and looking up dotted names.
 * [croc.interpreter](http://jarrettbillingsley.github.com/Croc/docs/croc.interpreter.html) - The vast majority of the Croc API lies in here.
 * [croc.serialization](http://jarrettbillingsley.github.com/Croc/docs/croc.serialization.html) - The APIs for serializing and deserializing compiled Croc functions.
 * [croc.types](http://jarrettbillingsley.github.com/Croc/docs/croc.types.html) - Type declarations used by the API, as well as some other variables and constants.
 * [croc.utils](http://jarrettbillingsley.github.com/Croc/docs/croc.utils.html) - A utility library with a bunch of non-Croc-specific functionality.
 * [croc.vm](http://jarrettbillingsley.github.com/Croc/docs/croc.vm.html) - A module with a few VM-related functions.

## Library Tutorial

This is an informal introduction to using the native API.  It assumes that you more or less know how to program in Croc.

 * [[Introduction|API-Introduction]] - An overview of the basic concepts used throughout the native API.
 * [[Part 1|API-Part1]] - Setting up the host app and compiling and running code.
 * [[Part 2|API-Part2]] - Exchanging basic values between native and script code.
 * [[Part 3|API-Part3]] - Calling things from native code and creating native closures.
 * [[Part 4|API-Part4]] - Handling errors.
 * [[Part 5|API-Part5]] - Making a native class.
 * [[Part 6|API-Part6]] - Using coroutines.
 * [[Part 7|API-Part7]] - Making a native module.
 * [[Part 8|API-Part8]] - Using the binding library.
 * [[Part 9|API-Part9]] - Random fun stuff.

## Try it out!

The Croc distribution comes with a command-line interpreter called `croc`.  `croc` can be run in interactive mode (type the code in and it's run immediately), or it can be just run to execute a script file.  Because Croc allows for the Unix-style shebang (#!) at the beginning of scripts, you can use `croc` as the scripting host for Croc scripts (by putting "#!/path/to/croc" as the first line).

You can get both the Windows and Linux (both are 32-bit) executables of `croc` [here](https://raw.github.com/JarrettBillingsley/Croc/master/downloads/croccli.zip).  The Linux version of `croc` is compiled with readline support, so you must have libreadline and libhistory installed.

## Other Downloads

Here are some syntax highlighters for code editors:

 * [Croc Highlighter for vim](https://raw.github.com/JarrettBillingsley/Croc/master/downloads/croc.vim).  Installation: copy the file to `~/.vim/syntax` (if those dirs don't exist, create them).  Then in `~/.vim/filetype.vim` (again, if it doesn't exist, create it), add:
```
augroup filetypedetect
au BufNewFile,BufRead *.croc setf croc
augroup END
```
 * [Croc Highlighter for ConTEXT](https://raw.github.com/JarrettBillingsley/Croc/master/downloads/croc.chl). Installation: place in \YourConTEXTDir\Highlighters and restart ConTEXT.  It's registered with the .md extension.
 * [Croc Highlighter for Kate](https://raw.github.com/JarrettBillingsley/Croc/master/downloads/croc.xml). Installation: copy the file to ~/.kde/share/apps/katepart/syntax/ and it should just work.

## Addon Libraries

The standard libraries that come with Croc are useful for basic tasks, but sometimes you just need more power.  This is what addon libraries are for.  They're meant to be (mostly) standalone libraries which can be loaded into Croc to provide extra functionality.  These libraries are designed with both performance and integration with the standard libraries in mind.

>**Installation**
>**For instructions on installing the addons, [[follow this link|Addons-Installation]].**

 * [[PCRE Library|Addons-PcreLib]] - A binding to the popular libpcre library, which lets you use powerful Perl-Compatible regexes.
 * [[SDL Library|Addons-SdlLib]] - A binding to SDL, the Simple Direct-media Layer, useful for setting up windows for multimedia apps in a cross-platform way.  **Still a work in progress.**
 * [[GL Library|Addons-GlLib]] - A binding to OpenGL.  Works with the above SDL library, but you can use whatever you want to set up your GL contexts.  **Still a work in progress** but mostly complete.
 * [[Net Library|Addons-NetLib]] - A library providing basic socket-based networking support.  **Still very much a work in progress.**