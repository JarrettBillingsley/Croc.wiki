# Classes and Instances

In languages like C++, Java, and C#, the class models are large and complex - public versus private inheritance; multiple inhertiance; interfaces; virtual versus nonvirtual methods; final methods; static methods; public, private, and protected members; constructors; destructors; generics/templates... the list goes on and on. 

There is nothing about object-oriented programming that demands that classes be enormous juggernauts of functionality. All that has happened is that in these languages, classes are one of the only (or *the* only!) means of data and process abstraction, and so features just keep getting tacked onto them, leaving us with models that are unnecessarily complex and unorthogonal. Instead of just trying to ape its "big brothers," Croc has taken a decidedly different route for its class model, one which fits into a dynamic language much better.

What things do classes in these more complex models provide?

 * Existential type polymorphism through subtype relationships derived from the inheritance hierarchy.
 * Existential type polymorphism through virtual methods.
 * Universal and existential type polymorphism through generics or templates.
 * Namespacing through static members within classes.
 * Encapsulation through privacy qualifiers.
 * Resource management through finalizers/destructors and their associated semantics.
 * Process abstraction in languages without first-class functions (that is, Java).
 * Process abstraction through "frameworks," large classes that provide default functionality from which you derive and "fill in the blanks."
 * Reducing duplication of code through object composition, either through C++-style multiple/private inheritance, or through sub-objects, or through "adapter classes" (default implementations of interfaces). 

There are probably more that I'm not thinking of at the moment, but let's look at some reasons why this model would be a bad fit for Croc:

 * In a dynamically-typechecked language, existential/universal type polymorphism is the *default mode of operation.* There is no need for a class inheritance hierarchy as any piece of code can use any type of object as long as it satisfies the interface that the code expects. This also removes the need for virtual methods (since all method dispatch is dynamic anyway) and generics (since code can work with any type, by default).
 * Furthermore, just because a class derives from another class in a dynamic language, it doesn't mean that the derived class even remotely resembles the base class. It could have a completely different set of methods.
 * Croc already has namespace objects dedicated to storing name-value pairs. There's no need to use classes for that.
 * Privacy qualifiers are nice, but in a dynamically-checked language they require a significant amount of runtime checking, and they interfere with writing elegant code that uses objects. For a while, Croc did have a privacy mechanism, but it was deemed too complex with too little benefit. Languages like Python have used an "honor system" for privacy, and nothing seems to have exploded as a result.
 * Croc has first-class functions, so classes don't need to fill the role of process abstraction.

So with that being said, Croc's class model has been designed as follows: There is no need for inheritance or virtual method dispatch, and typechecking against classes is almost useless, so **there is no inheritance tree.** There *is* however a concept of "base classes", but they are used to build classes compositionally, which allows you to reduce duplication of code. There is a finalizer mechanism, since resource management in a garbage-collected language is important. Beyond that, the class model provides pretty much the bare essentials needed: a way to specify the data an object holds, and a way to specify operations on that data.

## Classes

Classes hold two things: *fields* and *methods*, collectively called *members.* Fields and methods are stored in separate tables in the class object, but **the namespace of fields and methods overlaps.** What that means is that you can't have a field and a method of the same name; the names have to be unique across all of the class's members.

The difference between fields and methods is in what happens when the class is instantiated. When you create an instance of a class, the fields are copied from the class into the instance, but the methods are not. 

There is no requirement for the methods to be functions, or for the fields to be non-functions; both the methods and fields can be any type.

## Class declarations

Class declarations are specified by this grammar:

```
ClassDeclaration:
    (local | global)? class Identifier (: List(Expression))? { ClassMember* }

ClassMember:
    Decorators? override? SimpleFunctionDeclaration
    Decorators? override? this FunctionBody
    Decorators? override? Identifier (= Expression)? StatementTerminator
```

Just like function and namespace declarations, the class object can end up in a local or global variable, depending on where it appears. If there is no `local` or `global` before the class declaration, at top-level it will be global, and inside functions it will be local.

After the class name is an optional list of one or more "base classes." Remember, there is no inheritance hierarchy in Croc, and classes do not "know about" their base classes. Instead, the way a base class works is that its members are simply copied into the class being declared.  If there is a name conflict between members added from multiple base classes, it is an error. 

Then comes the class members. There are two kinds of members: methods and fields. Methods will be added into the class's method table, and fields will be added into the class's field table.

There is a special syntactic form for one common kind of method: the constructor. The syntax is borrowed from the D language and looks like this:

```croc
class C
{
    this() writeln("C ctor!")
}
```

`this()` is just shorthand for `function constructor()`; they are completely equivalent, and the method really will be called "constructor".

Note that the determination of whether a class member is a method or a field is syntactic, not based on the type of the member. For example:

```croc
class C
{
    function f() {} // added as a method named "f"
    g = function() {} // added as a field named "g"
}
```

Furthermore, you are free to add methods and fields programmatically after declaring the class, through functions provided in the `object` standard library:

```croc
class C {}
object.addField(C, "x", 5)
object.addMethod(C, "f", function f() {})
```

## Privacy and name mangling

As mentioned earlier, Croc has no actual class member privacy mechanism, but the convention is to mark members which are not part of the class's public interface with an underscore at the beginning of the name.

```croc
class C
{
    _donttouch = 5
}

local c = C()
c._donttouch = 10 // this works, but it stands out as being "wrong"
```

There is, however, a feature that makes it even more awkward and difficult to access class members from outside the class they were defined in: put *two* underscores at the beginning of the member name. Inside a class, any identifier in a member declaration or any identifier used in field position (that is, after a dot) that starts with two underscores will be prepended with the name of the class in which it appears. That sounds complicated, but it's simple:

```croc
class C
{
    __donttouch = 5
    function print() writeln(:__dontTouch)
}

local c = C()
c.print() // prints 5
```

In reality, this desugars to:

```croc
class C
{
    C__donttouch = 5
    function print() writeln(this.C__dontTouch)
}
```

Using these double-underscore names can also help avoid name clashes among private members when a class is derived from. This will be discussed a little further down.

## Class freezing

Croc lets you modify the members of classes after they are defined, but only until the class is *frozen.* Classes are frozen in these situations:

 * When the class is used as a base class for another class
 * When the class is instantiated
 * When you use the `object.freeze` function on a class to deliberately freeze it

Before the class is frozen, both methods and fields may be freely added, removed, and changed. After the class is frozen, the method table becomes read-only (*note:* this may change), and the field table becomes read-write. No members may be added or removed after the class is frozen.

At freeze-time, a few things happen:

 * The class's `constructor` method is looked up, and if any exists, and it's not a function, an error is thrown.
 * The class's `finalizer` method is looked up, and if any exists, and it's not a function, an error is thrown.
 * **Implementation-specific:** the class's data members are optimized for fast creation of class instances.
 * The class is marked as frozen.

Classes are frozen for a few reasons. One, whether or not a class has a finalizer must never change during the lifetime of the class; this simplifies implementation. Two, fixing the fields makes it easy to write fast implementations of class instantiation. Three, it prevents malfunctioning code from messing with the definition of classes which other code may still rely on.

## Instantiating classes

Instantiating a class is performed by calling the class as if it were a function:

```croc
class C {}
local c = C() // c is a new instance of class C
```

When you instantiate a class, any constructor is called on the new instance with the parameters passed to the class as the parameters to the constructor:

```croc
class C
{
    x
    this(x) :x = x
}

local c = C(5)
writeln(c.x) // prints 5
```

## Base classes and `override`

Next, let's talk about base classes. Croc uses a compositionally-oriented class model where base classes' members are copied into the class that derives from them. For example:

```croc

class Base
{
    x = 5
    function printX() writeln(:x)
}

class Derived : Base // copy all of Base's members into Derived
{
    function incX() :x++
}

local d = Derived()
d.incX()
d.printX() // prints 6
```

Even though `Derived` in this example uses `Base` as its base class, there is no "link" to `Base` from `Derived`. This has consequences in situations like where you want to change the behavior of a method inherited from a base class.

Actually, let's try that: 

```croc
class Base
{
    function printMessage() writeln("message from Base!")
}

class Derived : Base
{
    function printMessage() writeln("message from Derived!") // oops
}
```

If you try to run this code, you'll get an error in `Derived`'s declaration to the effect of "attempting to add method 'printMessage' which already exists in class 'Derived'". This is because `printMessage` was copied from `Base` into `Derived` before `Derived`'s members were added. Uh oh!

In this case, you have to use the `override` keyword to signify that the member you are adding is replacing an existing member:

```croc
class Derived : Base
{
    override function printMessage() writeln("message from Derived!") // yay
}

local d = Derived()
d.printMessage() // prints "message from Derived!"
```

The `override` keyword will only allow you to add the member if one of the same name and type (field vs. method) already exists. For example:

```croc
class A
{
    x = 5
}

class B : A
{
    override x = 10 // this is fine
    override function x() {} // error: trying to replace field x with method x
    override y = 20 // error: no member y to override
}
```

As mentioned, if you have multiple bases and they have conflicting member names, it is an error. Usually this isn't a problem with public interfaces, but private fields might clash for no good reason. For example:

```croc
class Base1
{
    _x = 5
    function foo() writeln(:_x)
}

class Base2
{
    _x = 10
    function bar() writeln(:_x)
}

class C : Base1, Base2 {} // error! _x is already defined.
```

The solution is to use the aforementioned double-underscore member names on private members in classes which you expect to be derived from:

```croc
class Base1
{
    __x = 5
    function foo() writeln(:__x)
}

class Base2
{
    __x = 10
    function bar() writeln(:__x)
}

class C : Base1, Base2 {} // works!
local c = C()
c.foo() // prints 5
c.bar() // prints 10
```

This is because the fields are actually named `"Base1__x"` and `"Base2__x"`, so there is no longer any name conflict.

## "Supercalls"

Sometimes you want a method to do *mostly* the same thing as a base class's version, but you want to do something else in addition. In other languages you'd perform a "supercall" to do this, which calls a base class's implementation of a method.

In Croc, there are no links between classes, so there is no built-in mechanism to do this, but fortunately it's easy to do it manually:

```croc
class Base
{
    function printMessage() writeln("message from Base!")
}

class Derived : Base
{
    override function printMessage()
    {
        write("let me say something first. and now: ")
        (Base.printMessage)(with this) // tada
    }
}

local d = Derived()
d.printMessage() // prints "let me say something first. and now: message from Base!"
```

The line in question is `"(Base.printMessage)(with this)"`. The parentheses are around `Base.printMessage` so that we can use the `with` to pass `this` as the context (you can't use `with` on method calls). This does the exact same thing as a supercall would in other languages, except it's more flexible. You can delegate functionality to any of the base classes, or other classes that your class didn't derive from, or free functions, or *anything* that you can call. 

## Finalizers

There has always been an impedance mismatch between garbage-collected languages and OS APIs. OS APIs expect you to manually close/release resources that you open/allocate, but in a garbage-collected language, there is no explicit deallocation. One way of dealing with this is finalizers. A finalizer is a method that is called on a class instance when it is collected as garbage, before it's deleted. You can use the finalizer to release system resources.

It's good practice to make finalizable classes as small as possible, practically just thin wrappers around the resources they manage. Furthermore, you cannot derive from any class with a finalizer; this avoids problems of "multi-level" finalization and encourages you to write classes which reference finalizable classes instead of incorporating them.

Writing a class with a finalizer is easy: just add a method named `finalizer`. 

```croc
class F
{
    function finalizer()
        writeln("goodbye, cruel world")
}

local f = F()
f = null // remove reference to the instance
gc.collectFull() // prints "goodbye, cruel world" when f is collected
```

There are some serious restrictions when the finalizer is run:

 * The GC is disabled, meaning that if you allocate a bunch of memory, you can cause an out-of-memory condition. 
 * If any exception is thrown in the finalizer, it is a severe error which can cause the host program to terminate.
 * Global variables may not even exist when the finalizer is run!

Finalizers also increase the time it takes to perform garbage collection, as they are run at the end of a GC cycle. So make as few classes finalizable as possible, keep your finalizers short, don't allocate memory in finalizers if you can help it, and never let them throw errors. 

On that last restriction: depending on the implementation, globals may not be accessible when the Croc VM is being cleaned up. Therefore you need to copy any globals that you need to access in your finalizers into locals outside the class. See the example below for a demonstration.

If you make a finalizable class, it's probably also a good idea to provide a means to explicitly release the resource it holds, and make your finalizer detect if this has happened. For example:

```croc
// Copy this global func into a local so that we can be sure it's accessible
// when the finalizer is run.
local closeNativeFile = closeNativeFile

class File
{
    _f

    this(filename: string)
        :_f = openNativeFile(filename)

    function finalizer()
    {
        if(:_f is not null)
            :close()
    }

    function close()
    {
        closeNativeFile(:_f)
        :_f = null
    }
}

local f = File("test.txt")
// do some stuff with f
f.close() // close it explicitly
// now, when f's finalizer is run, nothing will happen since the file was already closed
```

## Hidden Fields

**This is a reference implementation feature and is not binding for other implementations.** 

The Croc reference implementation provides another feature for classes and instances: hidden fields. These are not meant to be "private fields" in the typical class model sense. Instead, these are intended for instance fields which you don't want script code to be able to access.

One of the design guidelines for Croc and its standard libraries is that *script code should never be able to crash the host unless the host gives it the explicit ability to do so.* Some classes have to hold references to objects which, in the hands of script code, could crash the host if reassigned. Hidden fields are meant for these sorts of "critical" data members.

As an example, the PCRE addon library defines a `Regex` class which wraps a libpcre regex object. libpcre returns this object as an opaque pointer, and the PCRE addon stores this as a `nativeobj` hidden field in the `Regex` class. If script code could access this field, it could swap out that `nativeobj` with a totally different `nativeobj` (like one that doesn't even point to a libpcre regex) and cause the host to crash with a memory access violation. Pretty much any case where you need to store a `nativeobj` is a good candidate for a hidden field.

Since hidden fields aren't really part of the class model, they won't be documented here, but instead over in the API section (TODO: write that and link it here).