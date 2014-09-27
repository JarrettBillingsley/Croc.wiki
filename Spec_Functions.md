# Functions and Funcdefs

First, let's talk about function declarations.

```
FunctionDeclaration:
    (local | global)? SimpleFunctionDeclaration

SimpleFunctionDeclaration:
    function Identifier FunctionBody

FunctionBody:
    '(' Parameters? ')' (Statement | = Expression)

Parameters:
    (this : Type | Parameter) (, Parameter)* (, vararg)?
    vararg

Parameter:
    Identifier (: Type)? (= Expression)?
```

Functions can be declared anywhere.

There are two places the function can end up - in a local or in a global.

If you declare a function without the 'local' or 'global' keywords, it defaults to a global at module-level, and to a local everywhere else. Thus the following code:

```croc
module x
function foo()
{
    function bar() {}
}
```

is exactly equivalent to:

```croc
module x
global function foo()
{
    local function bar() {}
}
```

which is in turn equivalent to:

```croc
module x
global foo = function()
{
    local bar // note this is split up; see below
    bar = function() {}
}
```

When you declare a local function, the local is declared *before* the function is actually put into it. This is so that local functions can recursively call themselves, since local variables do not become active until after their declarations.

A problem that comes up is when local functions need to be able to "forward reference" other local functions. Since function declarations are compiled in order, local functions declared earlier in the code do not know of later local functions. So if you have mutually recursive local functions, you must "forward declare" the second one with a local declaration, and then define the function later:

```croc
local bar

local function foo(x)
{
    if(x > 5)
        bar(x) // calls local bar
}

bar = function(x)
{
    --x
    foo(x)
}
```

Mutually-recursive global functions do not need this kind of forward declaration.

## Names

Functions do have names, but they are just for debugging and error messages. The name of a function is determined at compile-time by the name of the slot it is assigned into, unless no name can be determined, in which case it's just given a dummy name based on its location in the source file:

```croc
function foo() {} // named foo
local bar = foo // still named foo, even if you call it as bar()
local baz = function quux() {} // named quux since it was explicitly given
local x = function() {} // named x
local t = {}
t.f = function() {} // named f
t[5] = function() {} // named something like <literal at filename.croc(7:8)>
```

## Parameters

In a dynamic language, it's easy for things to go wrong when you make mistakes like passing the wrong number or types of parameters to a function. Croc tries to make it easy to make robust programs, and one of the ways it does that is by providing a rich set of features to specify the number and types of parameters that functions accept.

First, let's talk about the number of parameters a function has. A non-variadic function takes a finite number of parameters and no more, while a variadic function can take any number of parameters. Variadic functions are discussed in more detail further down, so we'll just talk about non-variadic functions here.

If you have a function declared like so:

```croc
function f(a, b) {}
```

`f` can take two parameters, but no more. It can also take *fewer* than two parameters, in which case the unpassed parameters will take on the value `null`. For example:

```croc
f()        // a and b inside f will both be null.
f(1)       // a will be 1, b will be null.
f(1, 2)    // a will be 1, b will be 2.
f(1, 2, 3) // error; too many parameters passed.
```

### Parameter type constraints

The dynamic nature of Croc is both a strength and a weakness: it can lead to much more general, simple-to-write code, but at the same time it can make errors that would be a trivial compile-time error in a statically-typed language difficult to see or diagnose. If a function expects a certain type or types for its parameters, and another type is passed, the function may still work correctly, or it may malfunction in confusing ways, or it may *seem* to work correctly, but return bogus values or store bogus data that causes confusing errors later in program execution.

In order to help alleviate some of these typing issues, Croc supports **parameter type constraints**. With these, you can restrict what types parameters may accept. The types are still checked at runtime, but you will at least get a reasonable error message (and a graceful failure instead of a malfunctioning program).

Don't let the syntax or the idea of parameter type constraints fool you -- parameter type constraints are not the same as statically-typed parameters. You can't use them to overload functions with different "signatures;" the typechecking occurs at runtime inside the function body and is not part of its public interface. They also cannot be checked at compile time. The function must actually be called in order for the typechecking to occur.

Here are the grammar rules pertaining to parameter type constraints:

```
Type:
    BasicType
    ! null
    not null
    any
    @ DottedName

BasicType:
    BasicType '|' BasicType
    null
    bool
    int
    float
    string
    table
    array
    memblock
    function
    class
    instance (DottedName | ('(' Expression')'))?
    DottedName
    namespace
    thread
    nativeobj
    weakref
    funcdef
```

Parameter type constraints are optional and come after the parameters they constrain (but before any default values, which we'll get to in a bit).

The first type constraint is `any`. This means any type can be passed to this parameter, and is the same as not putting any constraint at all.

The second is `!null`, which can be equivalently spelled `not null`. Obviously, this means that `null` can't be passed to this parameter, but any other type is fair game. Since unpassed parameters, get `null` as their values, you can use this to ensure that an otherwise unconstrained parameter is given some value.

Next come the basic types, most of which are self-explanatory. Note that the basic types which are not already keywords aren't actually keywords here, they're just specially-interpreted identifiers. So `table` is not a keyword, it just takes on special meaning in parameter type constraints.

You can chain together multiple basic types by using a pipe character (chosen because it reads as "or"). For instance:

```croc
function f(x: string, y: int|float){} // x takes strings; y can take ints OR floats.
```

For parameters that are instances, there are several options:

```croc
class X {}
class table {}
local types = [X, table]

function a(x: instance) {} // x accepts instances of any class
function b(x: X) {} // x accepts instances of class X
function c(x: table) {} // x accepts tables, NOT instances of class table!
function d(x: instance table) {} // x accepts instances of class table, NOT tables!

// This one's weird: x accepts instances of the class given by types[y], where y is the second param
function e(x: instance(types[y]), y: int) {}
```

In all the cases where the parameter must be a specific class type, the check is performed by seeing if `param.super is Classtype`.

Lastly, if the built-in type constraints aren't powerful enough for your needs, you can make your own with custom type constraints. You can't mix them with any other kind of constraint, but they can do any kind of check you like. The way they work is that the custom parameter constraint should be a callable value which is called with the value of the parameter and should return a boolean value. If it returns false, the check fails and an error is thrown. For example:

```croc
function nonnegative(x: int|float)
{
    return x >= 0
}

function sqrt(x: @nonnegative)
{
    // we know here that x is an int or float and it's greater than or equal to 0.
}
```

Custom parameter type constraints can be thought of as sugar for:

```croc
function sqrt(x)
{
    assert(nonnegative(x), "Parameter 1 does not satisfy the custom constraint 'nonnegative'")
}
```

### Default parameters

You can give parameters default values in Croc. They are very forgiving: the default can be any expression evaluatable at run-time; you can reference other parameters before or after; and you can put non-default parameters after default parameters. This is because default parameters are just sugar for writing a conditional assignment to the parameter at the beginning of the function. Default parameters are then evaluated in the order they are declared. Here is an example of default parameters:

```croc
function foo(x: int, y: int = 10, z: int)
{
    // the default param above is the same as if we wrote "y ?= 10" right here.
    writefln("{}, {}, {}", x, y, z)
}

foo(3, 4, 5); // prints 3, 4, 5
foo(5, null, -1); // you can "skip" parameters by giving them null; this prints 2, 10, -1
```

Note that in this example, `y` was given a parameter type constraint of `int`, but we passed it `null` successfully. This is because if you give a parameter a default value, it will implicitly be given an extra `null` parameter type constraint, since otherwise the default parameter mechanism would not work. Thus `y`'s parameter type constraint is really `int|null`.

## The `this` Parameter

Every function in Croc has an implicit first parameter named `this`. When a method is called on an object, `this` holds the object on which the method was called.

If a function is called as a free function (i.e. not as a method), the `this` parameter will contain `null`. The following code:

```croc
function func()
    writeln(this)

func()
```

will print out "null".

When you index a function out of an object using a dot expression, the call becomes a method call. In a method call, the identifier or expression to the right of the dot is the name of the method to look up. The expression to the left of the dot is where the method will be looked up, and is used as the `this` parameter to the function when it's called. So the following code:

```croc
local t =
{
    function f()
        writeln(this)
}

t.f()
```

will print something like "table 0x0012abc0". This is because when we access f from t, t is passed as the `this` to f.

Note that if you want to access a function out of a field of something, but don't want it to be a method call, you must put the function expression within parentheses:

```croc
// continuing from the above snippet:
(t.f)() // would print "null"
```

If you want to use an arbitrary value as the `this` parameter to a function, you can do so by using the `with` keyword:

```croc
function func()
    writeln(this)

func(with 5) // prints 5, since 5 is passed as the 'this' parameter
```

You can only use `with` on non-method calls, so you'd have to do something like `(t.f)(with 5)` to call a method with a custom `this` parameter.

## Variadic Functions

A variadic function is one whose parameter list ends in the "`vararg`" keyword. Unlike non-variadic functions, variadic functions can be called with any number of parameters. Extra arguments beyond any regular parameters will be accessible within the function through the **vararg expression**, as well as through some special syntactic forms (see [Expressions](Spec_Expressions) for more info on that). Basically, a vararg expression will return all extra values passed, in the order that they were passed.

```croc
function foo(x, y, vararg)
{
    writef("foo: {}, {} ", x, y)

    // [vararg] constructs an array whose members are the extra arguments passed
    foreach(i, v; [vararg])
        writef(", args[{}] = {}", i, v)

    writeln()
}

foo(3, 4) // prints "foo: 3, 4"
foo(5, 6, 7) // prints "foo: 5, 6, args[0] = 7
```

Because a vararg expression returns a list of values, it can be used to "forward" varargs to other variadic functions:

```croc
function myWriteln(vararg)
{
    writeln("myWriteln: ", vararg)
}

myWriteln(4) // prints "myWriteln: 4"
```

If you want to actually manipulate the varargs without having to allocate an array, there are special syntactic forms for doing so. 'vararg' can be accessed like a pseudo-array:

```croc
function foo(vararg)
{
    // get the number of varargs with #vararg
    writefln("got {} args", #vararg)

    for(i: 0 .. #vararg)
    {
        if(!isString(vararg[i])) // get or set the i'th vararg by indexing it
            vararg[i] = toString(vararg[i])
    }

    // slice varargs. this gives multiple values, just like 'vararg' itself.
    writefln(vararg[1..])
```

## The Function Body

In most C-style languages, the body of a function must be a block statement. Croc relaxes this requirement allowing any statement to be used as the function body.

```croc
function foo(x)
    return x + 2
```

In fact this function can be written even more tersely. You can make a function that just returns a value by using an equals sign followed by an expression as the body:

```croc
function foo(x) = x + 2
```

This extends to function literals:

```croc
arr.sort(function(a, b) = a.x <=> b.x)
```

And in fact there is an even shorter form for function literals, borrowed from Haskell:

```croc
arr.sort(\a, b -> a.x <=> b.x)
```

This last bit of code is exactly equivalent to:

```croc
arr.sort(function(a, b) { return a.x <=> b.x })
```

There is one last form of function literal that may as well be introduced here:

```croc
local f = \a, b { writeln(a, b) }
```

This is a Haskell-style literal, except instead of a single expression, it has a block statement just like a normal function.

## Funcdefs

Before we move on to function closures, let's first discuss *funcdefs*, short for "function definitions." 

Whenever you write a function literal or declaration in Croc, what really happens is that you are creating two objects. The first is a funcdef, which is created only once for each function that you write. The funcdef defines the "shape" of the function: the number of parameters it takes, whether or not it's variadic, its program code, and what variables it closes over (more on that in the next section). The second object is the function itself. This is created every time the function declaration/literal is executed. 

Normally you don't have to worry about this business at all, but funcdefs do crop up here and there, most notably as the result of compilation. When you compile Croc code, you don't get a function, you get a funcdef. This is because of something called **function environments.**

## Function environments

Every function -- or rather, every *funcdef*, and by proxy every function object created from that funcdef -- has an environment namespace which is used to look up global variables that are accessed from within that function. Initially, a funcdef has no environment. The environment namespace is associated with the funcdef when you create the first function from it. From then on, every function created from that funcdef must use the same environment namespace, or it is an error. This is why you get a funcdef when you compile Croc code: so you can associate it with your environment of choice. 

## Closures

This discussion of funcdefs and environments then brings us to function closures.

Functions in Croc are allowed to access globals, but they are also -- importantly -- allowed to access locals from enclosing functions. These "locals from enclosing functions" are known as "upvalues". If you're familiar with Lua and this all starts to sound familiar, you're in luck: closures in Croc work exactly the same way as they do in Lua.

For those not familiar with Lua, a *closure* is an object that contains a function paired with all the upvalues it accesses. You can therefore think of funcdefs and closures as having a similar relationship as classes and instances: the former defines what data is needed to be stored in the latter.

From a single funcdef, any number of closures can be created. When you create a closure, its upvalues point directly to the local variables in their enclosing functions. This means that nested functions can change the values of locals in their outer functions. Furthermore, *all* nested functions that refer to a variable refer to the *same* copy of that variable. For instance:

```croc
// This "top-level" area is actually a function itself.

local x = 0

function inc()
    x++ // accesses local in enclosing function
function dec()
    x-- // same

writeln(x) // prints 0
inc()
writeln(x) // prints 1
dec()
writeln(x) // prints 0
```

Notice that both `inc` and `dec` access the same `x` that the enclosing function is using.

Where things get interesting is when the enclosing function returns. When this happens, the upvalues are "closed"; that is, the value that they hold is copied onto the heap, and the inner functions continue to refer to those same values as if nothing has happened. 

This might sound a little magical, but the behavior is simple to understand in an example:

```croc
function counter()
{
    local x = 0
    function inc() { x++; return x }
    function dec() { x--; return x }
    return inc, dec // at this point, the upvalue x is closed.
}

local i, d = counter()

writeln(i()) // prints 1
writeln(i()) // prints 2
writeln(d()) // prints 1, as i and d share the same upvalue!
```

Furthermore, we can call `counter` again and receive *new* closures with their own value:

```
local i2, d2 = counter()

writeln(i2()) // prints 1
writeln(i2()) // prints 2
writeln(i2()) // prints 3
writeln(d()) // prints 0, since the original counter was at 1
```

We've created a kind of object here, where the "fields" are the upvalues and the "methods" are the `inc` and `dec` functions we returned from `counter`. 

Upvalues are closed whenever a scope ends. This also happens inside loops: each time a loop body is executed, any functions inside it get "fresh" upvalues:

```croc

local a = []

for(i: 0 .. 5)
    a.append(\->i) // \->i is a tiny function that just returns i

foreach(func; a)
    writeln(func()) // prints 0, 1, 2, 3, and 4
```

### Cacheable functions

Each function closure created from a funcdef has its own unique upvalues. But what if a function *has* no upvalues? What if it only accesses its own locals, and globals from its environment?

In this case, every closure created from that function would be identical. It would therefore be a waste of memory to allocate a new closure object every time the function declaration or literal is executed. Instead, the closure can be cached in the funcdef, and subsequent executions will simply reuse the same closure object.

A function with no upvalues is cacheable, and implementations are encouraged to take advantage of this fact. Among other things, it makes tiny predicate functions and the like practically cost-free; for instance, if you want to sort an array of objects based on a field, you might write:

```croc
arr.sort(\a, b -> a.name <=> b.name)
```

In this expression, the function literal has no upvalues, and can therefore be cached. If this line of code is executed repeatedly (say, in an inner loop), caching the function closure saves a significant amount of allocation and garbage-collection time.