# Types

Croc is *dynamically typed*, meaning that there are types, but variables are not typed, only the values they hold. So it's perfectly legal to write:

```croc
local x = 5
x = "hello"
x = [4, 5, 6]
```

Croc is also strongly typed, meaning there are very few "holes" in the type system in the form of implicit conversions. The only implicit conversion that exists is the promotion of ints to floats in mathematical operations which mix them (in which case the result will be a float).

There are two broad categories of types: value types and reference types. There are also "quasi-value" types, types which behave like value types but whose implementations may actually be more like reference types. From Croc's perspective, though, there's no difference between "true" value types and quasi-value types.

All types support testing for identity with the **`is`** and **`!is`** operators. All types also support testing for equality with the **`==`** and **`!=`** operators. For value types, identity and equality perform the same operation, but for reference types, identity and equality are two different concepts.

## Value Types

Value types all share two important properties:

1. **Value types are immutable.** That is, the data inside a value of a value type can never be changed. For example, you can't change what `5` refers to. `5` is always `5`, and when you add `1` to a slot holding `5`, you don't change the value of `5`; you change the value of the slot so that it holds `6`. 
2. Because value types are immutable, **they are also unique,** and therefore **equality and identity are the same.** For every possible value that a value type can take on, there is one and only one representation of that value. Because there is a one-to-one correspondence between values and their representations, every value is both equal to and identical to itself (but to no other values). For example, multiple slots can hold the value `5`, but in all of those slots, the bit pattern representing `5` will be identical; thus comparing two of those slots for equality or identity will yield the same result.

While all value types share these two properties, there's one property that they don't all share: where they're allocated. "True" value types are not allocated on the heap and are instead stored directly in the slots that hold them. "Quasi-value" types are actually allocated on the heap, but they behave like value types otherwise. Quasi-value types are *interned*, which means that for any given value of that type, there is exactly one heap object that represents that value. As a result, quasi-value types behave just like other value types: identity and equality are the same. 

Following is a list of value types and their descriptions.

| **Type**    | **Description** |
|-------------|-----------------|
| `null`      | Absence of a useful value |
| `bool`      | Truth value |
| `int`       | Signed 2's complement 64-bit integer |
| `float`     | Double-precision IEEE 754 floating-point number |
| `nativeobj` | Opaque host language object reference |
| `string`    | Immutable sequence of Unicode codepoints |
| `weakref`   | Weak reference |

### `null`

**`null`** is the value with which all uninitialized variables are initialized. `null` is a type of its own, and has only one value, which is `null`. `null` always equals and identical to `null`. In multiple assignments, extra variables on the left-hand side are given the value `null`. When calling functions, if not all parameters are given values, they are given `null` instead. `null` has no operations defined on it.

### `bool`

A **`bool`** can only hold the values **`true`** and **`false`**. You cannot perform any kind of mathematical operations on them. You can, however, compare them; **`false`** is less than **`true`**.

### `int`

An **`int`** is defined as as 64-bit signed integer. They can be compared, used in mathematical operations, and used in bitwise operations.

### `float`

A **`float`** is the same as a `double` found in many C-style languages: a double-precision IEEE 754 floating-point number. They can be compared and used in mathematical operations. When a mathematical operation is performed with one `float` operand and one `int` operand, the `int` operand is converted to a `float` before performing the operation.

### `nativeobj`

A **`nativeobj`** is a lightweight reference to an object held by the host application. Whether `nativeobj` is a true value type or a quasi-value type can depend upon the implementation. For example, in the reference D implementation, `nativeobj` values hold references to D objects that are allocated on the host app's heap. As a result, they are heap-allocated so that the reference they hold can be released from the host app. In a C implementation, they might just be simple pointers, and therefore may be true value types instead. In any case, `nativeobj` values cannot be created by script code and have no operations defined for them.

### `string`

A **`string`** is an immutable sequence of Unicode codepoints. `string` is a quasi-value type; `string` objects are allocated on the heap, but are also *interned*, meaning that for any given string value, there is exactly one string object that holds that value. This saves a lot of memory as there are often many, many repeated strings in Croc programs (such as the names of globals and fields).

As far as Croc programs are concerned, `string`s are just a sequence of Unicode codepoints. How the string data is actually represented internally is implementation-dependent. However, there is one important note on time complexity: **indexing into a `string` is a linear-time operation.** This may be surprising if you're used to constant-time character indexing with ASCII strings, but it's actually not as much of a hindrance as it might seem. Sequential string iteration (forwards or backwards) is still a linear-time operation, and most string-processing algorithms are simply forms of iteration. Furthermore, Unicode allows single "characters" to be built out of several sequential codepoints, so even if indexing by codepoint were constant-time, indexing by characters still isn't!

Because `string`s are immutable, string processing has to be done by slicing, concatenating, and appending strings, all of which create a new string. Because this can make complex string processing awkward or inefficient, Croc provides the `StringBuffer` class in the `string` library to serve as a mutable string type. `StringBuffer` allows for constant-time character indexing and slicing, which makes it ideal for complex string processing algorithms. 

### `weakref`

A **`weakref`** is a way to get a reference to a reference type value without controlling its lifetime. Normally, if an object is transitively accessible through any chain of references from either the stack or the globals, that object is considered alive and is not collected by the GC, and if it's not accessible, it will be collected. Weak references allow you to "keep tabs" on an object without the GC thinking that you want it to be alive. You can create a weak reference to an object, and if no "strong" references to that object exist, it will be collected and the weak reference will be updated to reflect that. Weak references cannot be created to value types as value types do not have a specified lifetime.

Weak references are quasi-value types, and must be interned: for any reference type object, there can be only one weak reference object that references it. Interning weak references makes it easy to change the weak reference when the object it points to is collected; only one weak reference object has to be changed.

## Reference Types

Reference types are allocated on the heap, and when assigned into a destination, only a reference to the same object is copied and not the object itself. Identity and equality diverge for reference types; identity only tests if two reference values are the same type and point to the same object, whereas equality will look "deeper" at the contents of the objects themselves.

| **Type**    | **Description** |
|-------------|-----------------|
| `table`     | A set of key-value pairs |
| `namespace` | A map from strings to values |
| `array`     | A list of values of any type |
| `memblock`  | A mutable block of memory |
| `function`  | A function closure |
| `funcdef`   | A compiled function definition |
| `class`     | A user-defined type |
| `instance`  | An instance of a class |
| `thread`    | A collaborative thread of execution |

### `table`

A **`table`** maps from any type (except `null`) to any type (except `null`) `tables` may not have `null` keys as that would interfere with the iteration protocol. That tables cannot have null values seems like a disadvantage; but in fact if a table is indexed and the key does not exist, `null` is returned. This means it's more like `null` values are stored for free.

### `namespace`

A **`namespace`** is a lot like a `table`. However, the keys are restricted to strings, and they *can* hold `null` values, unlike tables. The ability to hold `null` values is important, because unlike tables, attempting to access something from a namespace that doesn't exist is an error. These are used as symbol tables for the global variables and modules.

### `array`

An **`array`** is a sequential list of values of any type, indexed by integers. Indices start at 0, and go to the length of the array minus one (as in most C-style languages). There is no restriction on the types of values that can be stored in an `array`; the elements can be any mix of types.

### `memblock`

A **`memblock`** is a mutable block of memory. It can be any size and hold any arbitrary data. `memblock`s are very flexible; they can be used as generic data buffers, or passed off to native libraries in place of pointers, or even mapped to sections of memory by the host language to expose native data structures to Croc.

### `function` and `funcdef`

A **`function`** is a function closure, either written in Croc or created by the host program. A **`funcdef`** is the result of compiling the source code of a Croc function definition. Normally, `funcdef`s are hidden from view. `funcdef`s are to `function`s as `class`es are to `instance`s. A `funcdef` holds the "shape" of the function: its code, its constants, what upvalues it needs and so on. A `funcdef` cannot be called; a `function` closure must be created from it first. 

See [Functions](Spec_Functions) for more information on `function`s and `funcdef`s.

### `class` and `instance`

A **`class`** is a user-defined type. When you define a class, it actually creates an object that holds the class's members. An **`instance`** is just an instance of one of those `class` objects. Croc's object model is very simple and a little different than what you may be used to from C++-like languages. See [Classes](Spec_Classes) for more information on `class`es and `instance`s.

### `thread`

A **`thread`** is a separate thread of execution with its own call stack. By default there is one `thread` object, the "main thread", which your code runs in, unless you create your own `thread`s. `thread`s in Croc work collaboratively. A `thread` will only stop executing when it starts another `thread`, uses a `yield` expression, or returns from its main function.

See [Threads](Spec_Threads) for more information.