# Declarations

The various declarations in the language are defined by the following syntax.

```
DeclarationStatement:
	VariableDeclaration StatementTerminator
	Decorators? OtherDeclaration

Decorators:
	Decorator+

Decorator:
	@ DottedName ArgumentsWith?

OtherDeclaration:
	FunctionDeclaration
	ClassDeclaration
	NamespaceDeclaration
```

This page only documents variable and namespace declarations and decorators; for information on function declarations, see [Functions](Spec_Functions), and for class declarations, [Classes](Spec_Classes).

## Variable Declarations

```
VariableDeclaration:
	LocalVarDeclaration
	GlobalVarDeclaration

LocalVarDeclaration:
	local List(Identifier) (= ExpressionList)?

GlobalVarDeclaration:
	global List(Identifier) (= ExpressionList)?
```

Variables are defined much like any other C-style language, except in place of a type, you use the `local` keyword:

```croc
local x
```

You can declare multiple variables in one declaration:

```croc
local x, y, z
```

Variables can optionally have an initializer, which allows you to give the variable a value along with declaring it, rather than declaring it and giving it a value on separate lines. To initialize a variable (or variables), just write an assignment after the declaration:

```croc
local x = 5 // declares 'x' with value 5
local y, z = 1, 2 // declares 'y' and 'z' with values 1 and 2, respectively
```

Notice that the second declaration uses the same semantics as multiple assignment. This is also in contrast to the syntax used in other C-style languages.

If the variable is given no initializer, it defaults to the value `null`:

```croc
function func()
{
	return 1, 2
}

local w // w is null
local x, y, z = func() // x is 1, y is 2, z is null
```

When declared at top-level, 'local' variables are only visible within the module.

## Global Variables

Another kind of variable is a global variable. These are declared in much the same way as local variables:

```croc
global x = 5
```

Globals are inserted into the currently-executing function's environment namespace at runtime. This means that under normal circumstances they are inserted into the enclosing module's namespace. 

Attempting to declare a global variable more than once in the same namespace results in a runtime error. Attempting to access a global variable which doesn't exist by either reading or writing it will also result in a runtime error.

You should only use globals when you need to expose a symbol to other modules or namespaces. Everything else should be local.

## Namespaces

```
NamespaceDeclaration:
	(local | global) namespace Identifier (: Expression)? { NamespaceMember* }

NamespaceMember:
	Decorators? SimpleFunctionDeclaration
	Decorators? Identifier (= Expression)? StatementTerminator
```

Croc uses namespaces to hold symbols. The module system represents the module hierarchy and modules themselves with namespaces. You can also explicitly declare your own namespaces.

Namespace declarations look a lot like class declarations, and they work a lot like class declarations as well. You can create either local or global namespaces. If no 'local' or 'global' keyword is present, it defaults to global at module-level, and local everywhere else (i.e. inside functions). All namespaces have a name. Namespaces optionally can have a 'parent' namespace, which is given after a colon after the name. If no parent is given, it defaults to the environment namespace of the current function. You can force a namespace to have no parent by putting `null` as the parent. Namespaces can have functions and variables declared within them, and the syntax for doing so is identical to that of classes.

There are two things which deserve mention, and they are linked. One is the idea of a parent namespace. Module namespaces in Croc all have parents: each module namespace's parent is its owning package, or the global namespace if there is none. So with module `a.b`, `b`'s parent is namespace `a`, and `a`'s parent is the global namespace. The global namespace has no parent. This is used to create a hierarchy of namespaces for performing global lookup from functions. If a global is looked up in a namespace, and it is not found, it looks in the root namespace (that is, it follows the chain of parents until it finds a namespace with no parent) It looks for the global there, and if it doesn't exist, it's an error. This leads into the second item: function environments.

When you declare a function, it is implicitly associated with a namespace called its *environment*. Whenever a global access occurs within that function, it looks up the global in the function's environment using the process described above. By default, function environments are set to the same environment as the function that created them. In most cases, this will be the enclosing module, but within namespace declarations, it is set to the namespace in which it was declared.

## Decorators

Modules, class, function, namespace declarations, and members inside class and namespace declarations can be optionally prefixed by one or more *decorators.* These are a flexible mechanism for doing something with a value at the time of declaration. They're useful for performing automated tasks such as putting classes in some global registry, or wrapping functions in mocks, or attaching documentation to program objects (which the language provides! see [this page](Spec_DocComments) for more). 

The general idea behind decorators is that they are functions which take the value being declared as a parameter, and return a value which will be actually placed into the name being declared. This value can be the same as the one that was passed in, or the decorator can return a totally different value. The decorator syntax is just syntactic sugar around a plain old function call.

For example, take the following:

```croc
function deco(f)
{
    writefln("I'm deco, and I'm decorating {}!", nameOf(f))
    return f
}

@deco
function foo() {}
```

What will happen here is that at the time `foo` is declared, the line `"I'm deco, and I'm decorating foo!"` will be printed. `deco` is the decorator, although it doesn't really do anything; it just prints a message and returns the passed-in value unchanged. 

Let's look at what the declaration actually gets turned into once we remove the syntactic sugar:

```croc
function foo() {}
foo = deco(foo)
```

First the function is declared as normal, and then the decorator is called with the function as its parameter, and then the result is assigned back into the variable of the same name as the function was declared with.

Since decorators are just regular functions, they can take any number of parameters, and you can pass those parameters at the time of decoration as well:

```croc
function multiple(f, num: int)
{
    return function(vararg)
    {
        for(i: 0 .. num)
            f(vararg)
    }
}

@multiple(5)
function dumb()
    writeln("hi!")

dumb() // prints "hi!" five times
```

Notice that the decorator function gets its extra parameters after the value being decorated. Also, this decorator returns a different value than was passed in, so the variable `dumb` holds the function that it returned.

You can stack more than one decorator on a single declaration; when you do this, because of the fact that decorators are just sugar for function calls, they are executed last-to-first. Also, you are allowed to use either function call syntax for decorators (parens or the dollar signs), and you can access decorators out of objects using field notation. So for instance:

```croc

function deco(x, num: int)
{
    writefln("deco was given {}", num)
    return x
}

local t = {d = deco}

@deco$ 3
@t.d(2)
@deco(1)
function foo() {}
```

The above will print:

```croc 
deco was given 1
deco was given 2
deco was given 3
```

One final note on general decorator use: decorators don't *have* to be functions. They can be any callable type, including classes, threads, and instances which implement `opCall`. You have total flexibility!

We've already seen how decorators affect functions, so let's see how they affect other program elements.

### Decorators and Namespaces

You can place decorators on namespace declarations themselves, and on each member inside the namespace declaration. For instance:

```croc
@deco
namespace N
{
    @deco
    x = 5

    @deco
    function f() {}
}
```

Decorators are always called *after* the thing they decorate is finished. This means that in the above snippet, first `x` gets decorated, then `f`, and finally `N`.

It helps to look at what the above desugars to:

```croc
namespace N {}
N.x = deco(5)
N.f = deco(function f() {}) // though f's environment will be N.
N = deco(N)
```

Note that the namespace members are simply passed through their decorators before being field-assigned into N.

### Decorators and Classes

Decorators interact with classes much the same way they do with namespaces. For instance:

```croc
@deco
class C
{
    @deco
    x = 5

    @deco
    function f() {}
}
```

becomes:

```croc
class C {}
object.addField(C, "x", deco(5))
object.addMethod(C, "f", deco(function f() {}))
C = deco(C)
```

Very similarly to namespaces, though of course classes require that you add fields and methods in a special way.

Note that the owning class is already defined *before* the members have their decorators called, which means it's legal to refer to the owning class in parameters to members' decorators:

```croc
class C
{
    @deco(C) // this is legal, and refers to C BEFORE it's been decorated.
    function f() {}
}
```

### Decorators and Modules

Lastly, you can put decorators on modules themselves. Just put the decorator before the module statement:

```croc
@deco
module m

// other stuff here
```

The decorator will be given the module's namespace as the value to be decorated. Note that the value returned by the decorator will be effectively ignored, as the module system doesn't know or care about decorators on modules. It's still useful, though, to be able to decorate modules.

The decorator is called on the module *after* all its contents have been run, just like classes and namespaces. This means that you can actually forward-reference local variables in module decorators, the only place in the language where this is legal:

```croc
@deco(x) // uses the value of the local x...
module m
local x = 5 // ...which is defined down here!
```

This odd behavior is actually used by the built-in documentation comments to attach docs to modules.