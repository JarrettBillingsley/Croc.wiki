# Modules and Imports

Modules are the largest block of organization in Croc.

Modules usually have a one-to-one correspondence with files. A single file holds a single module. Module names can also be hierarchical, a relationship that maps well to common file systems.

Usually one uses modules to organize large portions of code. For example, if you were writing a game, you might have several modules such as "ai", "camera", "items", "sound", etc. with each module defining functions and classes pertinent to those areas of the game scripting.

## What's a module?

A Croc module file contains a single module, and a module is actually the body of a function. This function is known "top-level." When a module is first loaded, its top-level function's environment is set to the module's namespace, and the function is called. Additionally, the module's namespace is passed as the `this` parameter to the top-level function, so at top-level, using `this` gets you a reference to the current module's namespace. Return values from this top-level function are ignored.

Because the module's top-level function has its environment set to the module's namespace, when you declare global variables inside the module, they will be inserted into the module's namespace. All global accesses will also look first in the module's namespace, allowing you to access other globals in the same module unqualified.

The default module importing mechanism creates a hierarchy of namespaces for the modules that you import. At the root of Croc's globals is the `_G` namespace, which holds several "superglobal" functions and classes which are there for convenience. `_G` also holds the roots of the module namespace hierarchy. For example, suppose you have modules named "x", "a.foo", and "a.bar". Then the hierarchy would look like this:

```
_G
+ superglobals like writeln, Throwable and so on
+ x
| + x's members
+ a
  + foo
  | + a.foo's members
  + bar
    + a.bar's members
```

As you can see, x's namespace is directly inside `_G`, and a.foo and a.bar's namespaces are nested inside the intermediate namespace "a", which is inside `_G`. Each of these namespaces has its parent set to the namespace in which it is nested, so a.foo's parent is a, whose parent is `_G`. This way, global lookup works properly (globals in `_G` are visible in every module).

It is illegal for a module to have the same name as one of these intermediate namespaces. So in the above example, if you had a module named just "a", an error would be thrown when the conflict was detected (depending on whether "a" was imported before or after "a.foo" and "a.bar").

## Module declarations

The grammar for modules is as follows:

```
Module:
    ModuleDeclaration Statement* EOF

ModuleDeclaration:
    Decorators? module DottedName StatementTerminator
```

All modules must begin with a module declaration. 

```croc
module a.b
```

This declaration doesn't do a whole lot, but it does provide a useful place to attach module documentation, and you can also put decorators on the module. In addition, the default module importing mechanism is strict about the name that you put in the module statement. If it doesn't match the path and filename that the module was in, you'll get an error. 

As explained above, when you have any global declaration in a module, that global is inserted into the module namespace for other modules to see. Local declarations are visible only within the module. This means that at top-level at least, global and local are something like "public" and "private".

```croc
module a

// This will be seen as "a.x" from other modules.
global x = 5

// This is not visible to other modules.
local y = 10
```

Lastly, when you declare a module, you can also put decorators on it.

```croc
@someDeco
module a

// blah blah blah..
```

See [this section](Spec_Decls#decorators-and-modules) for how module decorators work.

## Imports

```
ImportStatement:
    import DottedName (as Identifier)? SelectiveImports? StatementTerminator
    import '(' Expression ')' (as Identifier)? SelectiveImports? StatementTerminator

SelectiveImports:
    : List(SelectiveImport)

SelectiveImport:
    Identifier (as Identifier)?
```

When you need access to symbols from other modules, you use an import statement. Import statements can appear any place a statement may appear, and are executed just as other statements. This means you can import modules conditionally. There are two forms of import statements; see [Statements](Spec_Statements) for info on that.

Import statements are actually just syntactic sugar. When you import a module, what's really happening is that the `modules.load` function is called. Writing `import a.b.c` is identical to writing `modules.load("a.b.c")`. However the import statement syntax gives you a concise means of extracting things from modules that would be tedious to do manually. 

Since modules are loaded only once into the global namespace, after they have been imported at least once, any code can actually see the module without importing it. However, it's much better to always explicitly import modules which the current module depends upon. This will avoid any problems if you were to change the order of module loading or if you change the names of modules. Always explicitly importing all necessary modules also makes it easy to keep track of dependencies between your modules.

The standard libraries are modules too, meaning you can import them. It might be a good idea to explicitly import optional standard libraries like `file`, since some hosts might disable the `file` library. That way, your script fails at load-time with an error saying that it can't find the `file` library, rather than failing at an arbitrary time later when it tries to access something out of the nonexistent `file` library.

### The Import Mechanism

Module importing is handled by the standard library, and can be customized. [The modules library page](Stdlib_modules) documents the mechanisms involved in loading a module. From the perspective of the language, though, all it expects is that `modules.load` takes a string of the module name and returns the imported module's namespace. 

### Scoping and Naming

Importing a module does not bring all its symbols into the current module's namespace. That is, if a module "foo.bar" has a global member "x", and you "`import foo.bar`", "x" will not be accessible directly. You will have to access it as "`foo.bar.x`".

There are two bits of syntax that make accessing symbols from other modules a bit easier. First is *import renaming*, and second is *selective imports*.

**Import renaming** is the act of importing a module, and then also declaring a variable which is an alias to that module. For example:

```croc
import some.really.long.name as short
```

This is semantically equivalent to the following:

```croc
local short = modules.load("some.really.long.name")
```

Now, you can access members of that long module name either with "`some.really.long.name.member`" or with "`short.member`".

**Selective imports** are similar to import renaming, except they bring in symbols that are inside the imported module.

```croc
import some.long.name: one, two, three
```

This is semantically equivalent to the following:
```croc
local __dummy = modules.load("some.long.name")
local one = __dummy.one
local two = __dummy.two
local three = __dummy.three
```

What a lot of typing saved!

Lastly there's one more kind of selective import, a *renamed* selective import:

```croc
import some.long.name: longFunctionName as short
```

This is equivalent to:

```croc
local __dummy = modules.load("some.long.name")
local short = __dummy.longFunctionName
```

You can also mix renamed and selective imports, if you need that for whatever reason. This:

```croc
import some.long.name as short: foo
```

is equivalent to:

```croc
local short = modules.load("some.long.name")
local foo = short.foo
```

Note that all selectively-imported and renamed names are declared as locals in the current function, which means they follow the same rules as regular local variables, and can be captured as upvalues in functions. Accessing upvalues is faster than accessing globals, so if you have a function from another module that you access often, it might be a good idea to selectively import it.