# Statements

Statements are the various logical structures that make up your program.

```
Statement:
	AssertStatement
	ImportStatement
	BlockStatement
	ExpressionStatement
	DeclarationStatement
	IfStatement
	WhileStatement
	DoWhileStatement
	ForStatement
	ForeachStatement
	SwitchStatement
	ContinueStatement
	BreakStatement
	ReturnStatement
	TryCatchStatement
	ThrowStatement
	ScopeActionStatement
	Assignment
```

## Statement Terminators
```
StatementTerminator:
	;

	// The following are not consumed
	EndOfLine
	}
	')'
	]
```

Statements in Croc may be terminated in several different ways. Like other C-style languages, they can be terminated with semicolons. However, they may also be terminated by an end-of-line, or any closing brace. Any statement terminator other than a semicolon is not consumed by the parser.

Unlike in languages like JavaScript, the end-of-line is a "hard" statement terminator. That is to say, if two subsequent lines could be interpreted either as a multi-line expression or as a pair of statements, they are always parsed as a pair of statements. This means you can elide semicolons without being worried about things like the following being incorrectly interpreted as single statements:

```croc
if(blah())
    return

foo() // this is a NEW statement, NOT "return foo()"!

a = x.f
(g).h() // this is a NEW statement, NOT "a = x.f(g).h()"!
```

Note, however, that statements *can* continue for multiple lines, if there is no ambiguity that that is what is happening:

```croc
a = x.f(
g).h() // these two lines are parsed as a single statement, "a = x.f(g).h()"
```

Empty statements (a lone '`;`') are disallowed in Croc. This is to alleviate a silly coding mistake, in which a statement which has a body is accidentally followed by a semicolon:

```c
// valid C code
while(x > 10); // The "body" is actually this single semicolon!
{
	// Not the loop body!
}
```

This is illegal code in Croc, since empty statements (the semicolon following the loop header) are disallowed.

## Assert Statements

```
AssertStatement:
	assert '(' Expression (, Expression)? ')' StatementTerminator
```

An assertion is a runtime consistency check. It checks a condition (the first expression), and if the condition evaluates to false, it throws an exception. If the condition evaluates to true, it does nothing.

The second expression, if given, is the message that will be used for the exception if the assertion fails, and must evaluate to a string. **This expression is not evaluated unless the first expression evaluates to false,** which means you can freely concatenate strings or call functions or whatever in the message without worrying about it affecting performance. If no second expression is given, it defaults to the string `"Assertion failure at <file>(<line>:<column>)"`.

Assertions work identically to the following code:

```croc
if(!condition)
	throw AssertError(message)
```

Except that implementations are highly encouraged to enable or disable assertions with a compiler switch. Disabling assertions will not generate any code for them.

## Import Statements

```
ImportStatement:
	import DottedName (as Identifier)? SelectiveImports? StatementTerminator
	import '(' Expression ')' (as Identifier)? SelectiveImports? StatementTerminator

SelectiveImports:
	: List(SelectiveImport)

SelectiveImport:
	Identifier (as Identifier)?
```

Import statements are how you create dependencies between modules. See [Modules](Spec_Modules) for more info on modules and imports.

## Block Statements

```
BlockStatement:
	'{' {Statement} '}'
```

A block statement is a group of statements enclosed in braces. The statements inside are executed in order. A block statement can be used anywhere a single statement can appear.

Block statements introduce a scope. Any variables declared inside the block are accessible only inside that block and any blocks inside it. Block statements can also exist on their own inside other blocks; they don't have to appear as the statement of a function or control statement.

## Expression Statements

```
ExpressionStatement:
	Expression StatementTerminator
```

You can evaluate expressions by using an expression statement. It is illegal to have a no-effect expression statement, such as `4 + 5;`. Any extra results of an expression statement are discarded.

Side-effecting expressions include function calls, method calls, yields, and any tree of `?:` expressions, `||` expressions, or `&&` expressions as long as any of their operands have side effects.

## Declaration Statements and Decorators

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

For information on the kinds of declarations and on decorators, see [Declarations](Spec_Decls).

## If Statements

```
IfStatement:
	if '(' (local Identifier =)? Expression ')' Statement (else Statement)?
```

I hope I don't have to explain what an 'if' statement is.

You can optionally declare a variable that will be assigned the value of the condition expression. The following code:

```croc
if(local x = something)
{

}
```

is similar to:

```croc
{
	local x = something
	if(x)
	{

	}
}
```

although it isn't entirely identical, since a variable declared in the condition is **not** visible in the 'else' block, if any exists.

Both the if body and the else body introduce a scope, so the following code, while not doing much, is legal:

```croc
if(x == 4)
	local x
else
	local x // not an error

// Neither x is accessible here; they were defined in nested scopes
```

## While and Do-While Statements

```
WhileStatement:
	while Identifier? '(' (local Identifier =)? Expression ')' Statement

DoWhileStatement:
	do Statement while Identifier? '(' Expression ')'
```

Nothing particularly interesting here, with the exception of *named loops*. In Croc, you can name loops by placing an identifier immediately before the loop condition. Then, when you use a `break` or `continue` statement, you can explicitly name the loop you want to break or continue. This is useful for breaking out of nested loops, for instance.

```croc
while outerLoop(someCondition())
{
    while(someInnerCondition())
    {
        if(blah())
            break outerLoop // a normal 'break' would just break the inner loop, but this goes...
    }
}
// ...down here!
```

Similarly to how you can declare a local variable in the condition of an if statement, you can do the same thing with while loops.

Both while and do-while statements introduce a scope like `if` statements. So again, the following code is legal:

```croc
while(false)
	local x

do
	local x // not an error
while(false)

// Neither x is accessible here
```

By making the condition always true, the only way to exit either kind of loop is with a `break` statement.

## For Statements

```
ForStatement:
	for Identifier? '(' ForInitializer? ; Expression? ; ForIncrement? ')' Statement
	for Identifier? '(' Identifier (: | ;) Expression '..' List(Expression) ')' Statement

ForInitializer:
	ForInitializer , ForInitializer
	Expression
	LocalVarDeclaration
	Assignment

ForIncrement:
	ForIncrement , ForIncrement
	Expression
	Assignment
```

There are two types of for loops: the C-style for loop, and the Numeric for loop. Both kinds of loops can be named, just like `while` and `do-while` loops.

The C-style for loop has four parts to it: the initialization, the condition, the increment, and the body.

The **initialization** is the first part inside the parentheses. It can be either any number of side-effecting expressions, assignments, or local variable declarations, or nothing at all. Thus, these are all legal:

```croc
for(f(); ...
for(i = 0; ...
for(i = 0, f(); ...
for(local i = 0; ...
for( ;...
```

The initialization is run once, before the loop begins. If you declare a variable inside the initialization, it will only be accessible within the rest of the loop header and in the body.

The **condition** is what is used to determine if the loop should continue to run. The condition is checked at the beginning of the loop; thus, like the body of a while loop, the body of a for loop may execute **0 or more times**. The condition is optional; by leaving out the condition, the only way to exit the loop is with a `break` statement.

The **increment** is any number of expressions evaluated at the end of the loop body, if the loop body is executed. This is commonly used to increment a loop index variable, hence the name. The increment expressions can be any expression, including assignments.

The overall function of a `for` loop can be summed up as follows:

```croc
{
	initializations;

	while(condition == true)
	{
		body;

		increments;
	}
}
```

Notice the block around the entire thing; this is because any variables declared in the initialization cannot be accessed after the loop.

The second kind of for loop is the Numeric for loop. Very often, you need a for loop to just iterate through a range of integer values. The C-style for loop is verbose and unnecessarily complex for these situations, and it can be hard to optimize them. Numeric for loops are made to be easier to type and faster to execute, as they have much simpler semantics.

You write a numeric for loop like so:

```croc
for(i: 0 .. 10)
	writeln(i)

// You can also use a semicolon instead of a colon. This doesn't mean anything different.
for(i; 0 .. 10)
	writeln(i)
```

Both of these loops will print out the values 0 through 9. Notice that the low limit is inclusive, but the high limit is noninclusive. This matches the semantics of slicing, and allows you to use an array length as the upper bound.

The counter variable is actually a local declared by the for loop, and is only accessible inside the loop body. You can change the value of this variable, but it will not have any impact on iteration; if you need to be able to "back up" or "skip" items in your iteration, you'll need to use a C-style for loop.

Croc doesn't care whether the first limit is less than the second or not. It will automatically figure out which way the loop is supposed to go, regardless of the ordering of the limits of the loop. Furthermore, the rule that the high limit is noninclusive holds for "backwards" for loops as well. Thus:

```croc
for(i: 10 .. 0)
	writeln(i)
```

Will print out the values 9 through 0. The reason this rule exists is so that the same limits will produce the same sequence of values, regardless of the order of the limits. This also makes it trivial to iterate through an array forwards or backwards:

```croc
local a = [1, 2, 3, 4, 5]

for(i: 0 .. #a)
	writeln(a[i])

for(i: #a .. 0)
	writeln(a[i])
```

After the limits, you can write an optional step value. The default step is 1; that is, the loop index will change by 1 every iteration of the loop (regardless of the direction). The step value you specify may not be 0. It can be positive or negative, but the sign doesn't matter; Croc will figure out which way the loop should go based on the limits, not the step. Notice in the following example, positive 2 is used as the step in both loops, regardless of whether the loop goes forward or back.

```croc
local a = [1, 2, 3, 4, 5, 6]

for(i: 0 .. #a, 2)
	writeln(a[i])

for(i: #a .. 0, 2)
	writeln(a[i])
```

## Foreach Statements

```
ForeachStatement:
	foreach Identifier? '(' List(Identifier) ; Expression (, Expression (, Expression)?)? ')' Statement
```

The foreach statement is commonly used to iterate through a container's elements, and perform a piece of code on each element. Again, like any other kind of loop, foreach loops can be named.

All indices are implicitly declared as local, and are only visible inside the loop. This means previously-defined variables cannot be used. This simplifies the implementation of foreach loops.

Foreach loops actually accept three values for the container, though commonly these are provided as return values from an "iterator bootstrap" function, usually in the form of an `opApply` metamethod. The first container value is the iterator function or thread; the second is the "invariant state," usually the container being iterated, which is passed as 'this' to the iterator; and the third is the "control," usually the current index.

If the first value given in the foreach container is not a function or thread, its opApply is looked up, and if it exists, it is called, retrieving the true iterator and states for iteration. If none exists, it is an error.

If the iterator is a function, each iteration of the loop, the iterator function is called with the invariant state as the 'this' parameter and the control as the first parameter. The iterator function is expected to return the new indices. Iteration ends when the first index that is returned is null. Otherwise, the first index is used as the control value for the next iteration of the loop.

If the iterator is a thread, before iteration begins, the thread must be in the 'initial' state. Each iteration of the loop, the thread is resumed with the invariant state as the 'this' parameter and the control as the first parameter. The iterator thread is expected to yield the new indices. Iteration ends *when the thread enters the dead state*. When that happens, any values that may have been returned are *not* used for a final iteration of the loop.

Operation of the foreach statement could be summed up as:

```croc
{
	local iterator, invState, control = .. // stuff after the semicolon
	local index1, index2 .. // names before the semicolon

	if(!isFunction(iterator) && !isThread(iterator))
	{
		iterator, invState, control = iterator.opApply(invState)

		if(!isFunction(iterator) && !isThread(iterator))
			throw "Error!"
	}

	if(isThread(iterator) && !iterator.isInitial())
		throw "Error!"

	while(true)
	{
		index1, index2 .. = iterator(with invState, control)

		if(isFunction(iterator))
		{
			if(index1 is null)
				break

			control = index1
		}
		else if(iterator.isDead())
			break

		body
	}
}
```

Notice that when opApply is called, it is passed the invariant state as a parameter. This allows you to pass values into opApply methods to, for example, choose different methods of iteration. As an example, the standard library provides implementations of opApply for strings and arrays which allow reverse iteration by passing in the string "reverse" as the parameter. For example:

```croc
foreach(i, v; [1, 2, 3, 4, 5], "reverse")
	write(v, " ")
```

This will print out the values "5 4 3 2 1".

There is also a special case when there is only one index given in the foreach loop header. In this case, there will be a hidden index inserted before the written index, which will be unusable, and so the written index will take on the values returned by the iterator function rather than the indices. So the code

```croc
foreach(v; [5, 10, 15])
	write(v, " ")
```

Will print "5 10 15" and not "0 1 2".

## Switch Statements

```
SwitchStatement:
	switch Identifier? '(' Expression ')' { List(CaseStatement) DefaultStatement? }

CaseStatement:
	case (List(Expression) | (Expression '..' Expression)) : Statement*

DefaultStatement:
	default : Statement*
```

Croc's switch statements are mostly similar to those in other C-style languages, with a couple differences.

The switch expression is evaluated. The result of the expression is searched for in the cases inside; if there is a case that has that value, execution continues there. If there is no case that matches the value, the default statement is executed. If there is no match to any case and there is no default statement, an exception will be thrown.

There are two types of cases: normal cases and ranged cases.

Normal cases just have a single value, or a list of values (which is the same as writing multiple cases with single values). Case values can be either constant or non-constant. When the switch is performed, first all non-constant cases are evaluated and tested against the switched value in the order that they are defined. If the switched value and the non-constant case value are the same type and they compare equal (calling the opCmp metamethod if needed), that case is jumped to. After any and all non-constant cases have been exhausted, it switches among any constant cases and the default case. You can get the best performance, then, by using more constant cases than non-constant cases, and by placing the most commonly-used non-constant cases near the top of the switch statement.

Ranged cases take the form "`case lo .. hi:`" and allow you to test if the switch value is in the range `[lo, hi]`. Note that the upper bound is **inclusive**, unlike in slices. This is more intuitive in cases, since you'll probably be using this to do things like "`case '0' .. '9':`" or "`case 'a' .. 'z':`". Ranged cases are evaluated by testing if the switch value is greater-or-equal to the low value and less-or-equal to the high value. If it is, the case is jumped to; otherwise the next case is evaluated. Note that the values may be non-constant, in which case there is nothing stopping you from making the low value higher than the high value, making it possible to make a case that is not possible to execute.

As in other C-likes, if the end of a case statement is reached, execution will continue with the next lexical case statement; that is, execution will "fall through."  Most of the time, this is not what is intended, and so in order to prevent this, most case statements end with a `break` statement. Using `break` inside a switch statement will jump to the statement following the switch statement. Switch statements can also be named, like loops.

## Continue Statements

```
ContinueStatement:
	continue Identifier? StatementTerminator
```

Continue statements can only be used inside `for`, `foreach`, `while`, and `do-while` statements. Using `continue` will immediately jump to the next iteration of the loop. In the case of `for` loops, the increment will be executed, the condition will be tested, and if the condition is true, the body will start again. In `foreach` loops, the iterator function will be called again, and if the first index is non-null, the body will start again. For `while` loops, it goes back to the condition and tests it again; for `do-while` loops, it will jump to the condition, test it, and if it is true, will run the body of the loop again.

If you put a name after the `continue`, it will continue the enclosing named control structure with that name. If no control structure named that exists, it is an error.

Continue statements cannot be used inside finally blocks to continue a control structure outside the finally, as continuing may or may not be legal based on the reason the finally block was executed:

```croc
while(cond)
{
	try
		foo()
	finally
		continue // illegal
}
```

## Break Statements

```
BreakStatement:
	break Identifier? StatementTerminator
```

Break statements can be used inside `for`, `foreach`, `while`, `do-while`, and `switch` statements. In the case of the loop statements, execution will jump directly to the statement following the loop statement. No conditions will be tested or increments will be run. In the case of `switch` statements, execution will also jump directly to the statements following the `switch` statement. Break statements only break the innermost breakable statement.

If you put a name after the `break`, it will break the enclosing named control structure with that name. If no control structure named that exists, it is an error.

Break statements cannot be used inside finally blocks to break a control structure outside the finally, as breaking may or may not be legal based on the reason the finally block was executed:

```croc
while(cond)
{
	try
		foo()
	finally
		break // illegal
}
```

## Return Statements

```
ReturnStatement:
	return List(Expression)? StatementTerminator
```

Return statements are used to exit a function, optionally returning any number of values.

An implicit `return` is inserted at the end of every function, so it is legal to write

```croc
function foo(x)
{
	if(x > 5)
		return 10
}
```

The function will return 10 if x is greater than 5, and null otherwise.

Return statements may not appear inside finally blocks. This is because returning may or may not be a valid action depending on the reason that the finally block is being executed.

### Tail Calls

When you return the value of a function call (such as in the code "`return foo()`"), that return-call is turned into *tailcall*. A tailcall is a form of call which does not increase the size of the call stack. Since the current function is returning, there's no need to keep its stack frame around, so its stack frame is removed and the stack frame of the function that is being called takes its place. You can use this to perform infinite recursion.

For a return statement to qualify as a tailcall, it must meet the following qualifications:
 * returns exactly one value
 * the single return value must be a function call of some kind (normal or method)
 * it must be outside a try or catch block

Here are some examples of tailcalls and not-tailcalls:

```croc
return foo() // tailcall
return obj.bar() // tailcall
return 3, foo() // not a tailcall; returning two values
return (foo()) // not a tailcall; have to adjust results to one value after foo() returns

try
	return foo() // not a tailcall; inside a try block
finally
	return forble() // illegal anyway
```

## Try-Catch-Finally Statements

```
TryCatchStatement:
	try Statement CatchClauses
	try Statement finally Statement
	try Statement CatchClauses finally Statement

CatchClauses:
	CatchallClause
	CatchClause+ CatchallClause?

CatchClause:
	catch '(' Identifier : DottedName ('|' DottedName)* ')' Statement

CatchallClause:
	catch '(' Identifier ')' Statement
```

Croc provides an exception handling mechanism similar to the one found in many other languages. You can throw exceptions, catch them, and have finally blocks which run regardless of whether an exception occurred or not.

The syntax used for setting up exception handling frames is almost the same as found in many other C-style languages. You use a try block, which sets up a handling frame. Code inside the try statement may or may not throw an exception. How the try block is left determines what handlers are executed.

Following a try block, there can be one or more catches, or one finally, or both. In the case of both (a try-catch-finally), it is semantically equivalent to a try-catch nested inside a try-finally. For example:

```croc
try
{
	// some exception-throwing code
}
catch(e)
{
	// the exception is caught and assigned to e.
	// the exception can be handled, and possibly re-thrown.
}
finally
{
	// if there is no exception in the try block, this is executed after it.
	// if the catch block catches the exception, this will still be executed after the catch block is finished.
}

// functionally equivalent to:

try
{
	try
	{
		// the try code
	}
	catch(e)
	{
		// the catch code
	}
}
finally
{
	// the finally code
}
```

There are two types of catch clauses: typed catches and "catchall" catches. 

Typed catches allow you to catch only certain types of exceptions, while letting other types continue up the call stack. A typed catch can catch exceptions of one or more type.

```croc
try
    blah()
catch(e: TypeError) {} // just catches TypeErrors
catch(e: NameError | ValueError) {} // catches NameErrors or ValueErrors
```

The exception object "matches" the catch clause if its class is the same as the class given in the catch clause. That is, the above is something like:

```croc
try
    blah()
catch(e)
{
    if(e.super is TypeError) {}
    else if(e.super is NameError or e.super is ValueError) {}
    else throw e // rethrow it, nothing could handle it
}
```

"Catchall" catches give no type and will catch any type of exception. If a try statement has a catchall clause, it must be the last catch clause (since any clauses after it would be impossible to execute).

```croc
try
    blah()
catch(e) {} // catches EVERYTHING
```

Inside try, catch, and finally blocks, there are some restrictions. Within try and catch blocks, you cannot perform tailcalls. Calls of the form "`return foo()`" will perform a normal call of "`foo()`" followed by returning the values that it returned. If tailcalls were allowed, the exception handling (EH) frames would be able to pile up infinitely deep. Inside finally blocks, `break`, `continue`, and `return` statements are disallowed. See their respective sections for more information.

Finally blocks are executed if their corresponding try block is left in any way. The try block could leave normally; return; break; continue; or throw an exception, and in all cases the finally block will be executed. Nested try blocks are executed in the reverse order of their nesting (most deeply-nested first, least deeply-nested last).

The scope action statements as described below are simply syntactic sugar for try-catch-finally statements.

## Throw Statements

```
ThrowStatement:
	throw Expression StatementTerminator
```

Throwing exceptions is how you signal major errors in Croc, and you do so with a throw statement. You can only throw class instances, and there are some standard exception class types declared in the standard library which the interpreter and standard libraries use.

When and exception is thrown, the call stack is unwound. Any finally clauses, `scope(exit)`, and `scope(failure)` statements are executed along the way. This continues until a catch clause which catches the exception type is found. At that point, the exception is put into that catch block's variable and execution resumes there.

If an exception escapes a thread, it will continue unwinding in the thread that resumed it from the point where the throwing thread was resumed. If an exception escapes the main thread, it is implementation-defined what happens (but the program cannot be allowed to continue to execute).

## Scope Action Statements

```
ScopeActionStatement:
	scope '(' (exit | success | failure) ')' Statement
```

Sometimes you want to do something upon exiting a scope based on some condition. For example, many times in system APIs you will have to "lock" some resource to gain access to it. Of course, you have to unlock it when you're done so that other code and the system can access it. In a language that has exceptions, if an exception is thrown between the lock and the unlock, the unlock is never called and the resource remains unavailable. This is bad. The typical way to combat this is with a try-finally:

```croc
resource.lock()

try
	// do some stuff here which may or may not throw an exception
finally
	resource.unlock() // called regardless
```

The problem with this is that even in small functions there is a large visual separation between the lock and the unlock. Then you add some code to the try block and it gets really hard to see.

Instead, in this case you can use a scope action statement; in particular, a scope(exit) statement.

```croc
resource.lock()

scope(exit)
	resource.unlock() // called regardless of how this scope exits

// do some stuff here which may or may not throw an exception
```

This does exactly the same thing as the first snippet, but it's very easy to see that the resource really is being unlocked. In fact, the latter statement *is* the same as the former. Scope action statements are really just syntactic sugar for more complex try-catch-finally statements.

scope(exit) statements are executed when the scope that contains them is exited in any way (normally, breaking, continuing, returning, or throwing). As was already demonstrated, this is because they're the same as using a try-finally.

scope(success) statements are executed when the scope exits in any way other than by an exception being thrown. Something like this:

```croc
stuff()
scope(success) foo()
rest()
```

is identical to:

```croc
stuff()

{
	local _succeeded = true

	try
		rest()
	catch(_exception)
	{
		_succeeded = false
		throw _exception
	}
	finally
	{
		if(_succeeded)
			foo()
	}
}
```

That is, "`foo()`" will only be executed if the rest of the statements completed successfully.

scope(failure) is the opposite of scope(success) and will only be executed when the scope is exited by throwing an exception. Something like this:

```croc
stuff()
scope(failure) foo()
rest()
```

is identical to:

```croc
stuff()

try
	rest()
catch(_exception)
{
	foo()
	throw _exception
}
```

scope(success) and scope(failure) are used less often than scope(exit), but they can still be very useful for things like logging.

Since scope(success) and scope(exit) are implemented in terms of finally blocks, they have the same restrictions as finally blocks: you cannot break, continue, or return from them. scope(failure) can, as it uses a catch block.

Because of the way they're rewritten as try-catch-finally statements, scope action statements will be executed in the reverse order that they were defined.

```croc
scope(exit)
	writeln$ "bar!"
scope(success)
	writeln$ "foo!"

return 5 // prints "foo!" and then "bar!"
```

One last thing: if a scope action statement appears as the last statement in a scope, it can be rewritten as a simpler form. That is, something like:

```croc
{
	stuff()
	scope(x) foo()
}
```

If 'x' is 'exit' or 'success', the entire scope statement will just be rewritten as "`foo()`", as the scope will always execute successfully. If 'x' is 'failure', the entire scope statement will be removed, as there is no way for "`foo()`" to be called; it is dead code.

## Assignments

```
Assignment:
	List(AssignmentLHS) = List(Expression)
	AssignmentLHS += Expression
	AssignmentLHS -= Expression
	AssignmentLHS ~= Expression
	AssignmentLHS *= Expression
	AssignmentLHS /= Expression
	AssignmentLHS %= Expression
	AssignmentLHS <<= Expression
	AssignmentLHS >>= Expression
	AssignmentLHS >>>= Expression
	AssignmentLHS |= Expression
	AssignmentLHS ^= Expression
	AssignmentLHS &= Expression
	AssignmentLHS ?= Expression
	++ PrimaryExpression
	-- PrimaryExpression
	PrimaryExpression ++
	PrimaryExpression --

AssignmentLHS:
	Identifier
	// Note - for these, the PostfixExpression must start with Identifier, 'this', ':', or '#'.
	PostfixExpression [ ]
	PostfixExpression [ Expression? '..' Expression? ]
	DotExpression
	// In addition to the above, this PostfixExpression may start with 'vararg'
	PostfixExpression [ Expression ]
```

Assignments in Croc come in two flavors: regular and multiple. Regular assignments are what you see in virtually every other imperative language: a single value being assigned into a single destination. Multiple assignments allow multiple destinations (on the LHS) and multiple sources (on the RHS), like so:

```croc
x, y, z = 1, 2, 3
```

The way sources are matched up to their destinations is as follows:

 1. If there is an equal number of sources and destinations, there is no problem; just copy the sources into the corresponding destinations.
 2. If there are more sources than destinations, the additional sources are discarded.
 3. If there are more destinations than sources, the additional destinations are set to `null`.

A cute idiom that falls out as a consequence of the way multiple assignment works is that a variable swap becomes a single line:

```croc
x, y = y, x
```

Multivalue-returning expressions (which include function calls of any type, varargs, sliced varargs, or the `yield` expression) also interact with multiple assignment, in that the number of sources is not known until runtime. The behavior is the same, though:

```croc
function f() return 2, 3
local x, y, z = 1, f() // x = 1, y = 2, z = 3
x, y = f() // x = 2, y = 3
local w
x, y, z, w = 1, f() // x = 1, y = 2, z = 3, w = null
```

The order of operations for assignments is as follows:

 1. The expressions on the LHS are evaluated left-to-right, up to but not including the final operation (see below).
 2. The expressions on the RHS are evaluated left-to-right.
 3. The RHS is moved into the LHS one value at a time, right-to-left.

Step one sounds a little funny, but what it means is that in code like this:

```croc
f().x = g()
```

First `f()` is called, and its result is stored in a temporary; then `g()` is called; and finally the temporary from `f()` is field-assigned with `"x"` as the field name and the value returned from `g()` as the value.

A question might come up: what is the output of the following code?

```croc
function f() return 5, 1

local a = [1, 2, 3]
local i = 0
a[i], i = f()

writeln(a)
```

Since the RHS is moved into the LHS right-to-left, you might be worried that `i` is assigned `1` before `a[i]` is evaluated, causing the output to be "`[1, 5, 3]`". This is not the case, because the LHS is evaluated *before* the assignment occurs. So even though `i` is assigned `1`, it is still `a[0]` which is assigned into, meaning the output is "`[5, 2, 3]`".

Assignment in Croc always does a simple copy of the type and value of the value(s) on the RHS into the destination(s) on the LHS. Assignment cannot be overloaded and no extra operations (such as implicitly calling functions on the RHS) will be performed.

**Operation assignments (*`op`*`=`)** - These operators are shortcuts for longer expressions. Instead of writing `x = x + 4`, you can instead write `x += 4`. In order for this to be possible, the expression on the left side must be both a valid lvalue, or "place to put a value", *and* a valid rvalue, or "source of a value". Additionally, the LHS is only evaluated once, which saves time for changing the value of a complex LHS, but means that any side effects of the LHS are only executed once.

The one exception is for indexing and field access, where the final indexing or field access will be used to retrieve the original value, then the operation assignment will be performed on that temporary value, and finally the indexing or field assignment will be performed to place the value back into the object. For example, the following pieces of code are equivalent in function:

```croc
a[x].y += z
```

and:

```croc
local base = a[x] // this part is only evaluated once
local temp = base.y // field access
temp += z // operation assignment
base.y = temp // field assignment
```

The one operation assignment that stands out is concatenation assignment (`~=`). It is the only "mutation" operator that can be applied to string objects, although because strings are immutable, it's not really modifying the string, only the reference to it. The other odd thing about the concatenation assignment operator is that if the RHS is a sequence of concatenations (such as "`a ~= b ~ c ~ d`"), the RHS will be treated as a list of values to be concatenated. That is, "`b ~ c ~ d`" will not be evaluated as concatenations; they will be appended as a list to "`a`". This has significance for the `opCatAssign` metamethod, which takes a variadic list of arguments.

The concatenation assignment operator works as follows:

 1. If the LHS is a string:
  1. If all the values on the RHS are strings, replace the LHS with the concatenation of the LHS and the RHS.
  1. Otherwise, throw an error.
 1. If the LHS is an array:
  1. If the RHS is an array, append the elements of the RHS array to the LHS array.
  1. Otherwise, append the single value on the RHS to the end of the LHS array.
 1. If the LHS is an instance:
  1. Attempt the `opCatAssign` metamethod with the RHS values as the variadic parameters.
 1. Otherwise, error.

Implementations may append the values to the end of an array (rule 2) in a group in order to minimize the number of memory allocations needed.

**Conditional assignment (`?=`)** - This is an operator which will only assign the value on the right hand side to the left hand side if the left hand side currently holds null. So the expression "`a ?= b`" is semantically equivalent to "`if(a is null) a = b`", although 'a' is only evaluated once. Note that 'b' is never evaluated if 'a' is not null.

This operator is actually used "secretly" by default function parameters. See the [functions](Spec_Functions) section for more info.

**Pre- and Post-Increment and Decrement** - These operators increment or decrement their target. Because they are assignments, they do not have a value, and therefore cannot be embedded in other expressions. The prefix forms are therefore semantically equivalent to the postfix forms; they only both exist for convenience. Their operation is as follows:

 1. If the target is an integer or a float, the operation is the same as adding or subtracting the integer value 1 to or from the value.
 2. Otherwise, error.