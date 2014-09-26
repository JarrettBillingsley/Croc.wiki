# Croc Grammar

This is the entire grammar for Croc, all in one place. It's split into two sections: one for lexical and one for syntactic.

A regex-like grammar syntax will be used to describe the lexical and syntactic productions of the language. Nonterminals always start with Capital Letters. Terminals are any other items, with the exception of some special characters. Nonterminals are specified as:

```
Nonterminal:
	OtherNonterm terminal OtherNonterm
	ProductionTwo
```

Multiple lines in the definition of a nonterminal correspond to multiple alternative productions. The productions themselves can be defined with the following metacharacters:

<table>
<tr><td>A | B</td><td>Alternation</td></tr>
<tr><td>A*</td><td>0 or more A's</td></tr>
<tr><td>A+</td><td>1 or more A's</td></tr>
<tr><td>A?</td><td>0 or 1 A's (optional A)</td></tr>
<tr><td>(A)</td><td>Used to group items and control order of operations</td></tr>
<tr><td>a .. z</td><td>Any character between 'a' and 'z', inclusive</td></tr>
<tr><td>'(' ')' '..' '|'</td><td>"Escaped" terminals; these mean literal characters in the source code, not grammar rules</td></tr>
</table>

Note that when `*`, `+`, and `?` are used as terminals, they are not escaped, as they only take on their special meaning when they appear immediately after an item; thus `A?` means an optional `A`, whereas `A ?` means an `A` followed by the literal character `?`.

# Lexical

Note that although all the grammar productions in this section have whitespace between the production items, there is no whitespace allowed between characters in the source other than that which is specified by the WhiteSpace rule. The spaces in the productions is simply for readability.

```
WhiteSpace:
	Space+

Space:
	' '
	\t
	\v
	\u000C
	EndOfLine
	Comment
	LinePragma

EndOfLine:
	\r
	\n
	\r\n
	EOF

EOF:
	<physical end of file>
	\0

Comment:
	// Character* EndOfLine
	NestedComment

NestedComment:
	/* (Character | NestedComment)* */

LinePragma:
	//#line (' ' | \t)+ Decimal ((' ' | \t)+ " Character* ")? EndOfLine

Token:
	Identifier
	Keyword
	StringLiteral
	IntLiteral
	FloatLiteral
	Symbol
	EOF

Symbol:
	+ | += | ++ | - | -= | -- | ~ | ~= | * | *= | / | /= | % | %=
	< | <= | <=> | << | <<= | > | >= | >> | >>= | >>> | >>>=
	& | &= | && | '|' | |= | || | ^ | ^= | = | == | ? | ?=
	. | '..' | ! | != | '(' | ')' | [ | ] | { | } | : | ,
	; | # | \ | -> | $ | @

Identifier:
	IdentifierStart IdentifierChar*

IdentifierStart:
	_
	a .. z
	A .. Z

IdentifierChar:
	IdentifierStart
	DecimalDigit
	!

Keyword:
	and | as | assert | break | case | catch | class | continue | default | do | else
	false | finally | for | foreach | function | global | if | import | in | is | local
	module | namespace | not | null | or | override | return | scope | super | switch
	this | throw | true | try | vararg | while | with | yield

StringLiteral:
	RegularString
	VerbatimString

RegularString:
	" (Character | EscapeSequence | EndOfLine)* "
	' (Character | EscapeSequence | EndOfLine)* '

EscapeSequence:
	\'
	\"
	\\
	\n
	\r
	\t
	\x HexDigit HexDigit
	\u HexDigit HexDigit HexDigit HexDigit
	\U HexDigit HexDigit HexDigit HexDigit HexDigit HexDigit HexDigit HexDigit
	\ DecimalDigit (DecimalDigit DecimalDigit?)?

VerbatimString:
	@" (Character | EndOfLine | "")* "
	@' (Character | EndOfLine | '')* '
	@` (Character | EndOfLine | ``)* `

IntLiteral:
	Decimal
	Binary
	Hexadecimal

Decimal:
	DecimalDigit (DecimalDigit | _)*

DecimalDigit:
	0 .. 9

Binary:
	0 (b | B) (BinaryDigit | _)+

BinaryDigit:
	0 .. 1

Hexadecimal:
	0 (x | X) (HexDigit | _)+

HexDigit:
	0 .. 9
	a .. f
	A .. F

FloatLiteral:
	Integer Decimal? Exponent?

Integer:
	DecimalDigit (DecimalDigit | _)*

Decimal:
	. (DecimalDigit | _)+

Exponent:
	(e | E) (+ | -)? (DecimalDigit | _)+
```

## Syntax

By the time syntactic analysis occurs, whitespace has been stripped by the lexical analysis, leaving only meaningful tokens. Thus these rules don't mention whitespace (with the exception of statement terminators). There is one 'meta-rule' that will be used repeatedly in the following grammar, for comma-delimited lists:

```
List(elem):
	elem (, elem)*
```

Thus, `List(X)` means a list of one or more X's, separated by commas.

One other useful rule is as follows:

```
DottedName:
	Identifier (. Identifier)*
```

This is a name which consists of one or more identifiers, separated by periods.

Now for the grammar itself:

```
Module:
	ModuleDeclaration Statement* EOF

ModuleDeclaration:
	Decorators? module DottedName StatementTerminator

StatementTerminator:
	;

	// The following are not consumed
	EndOfLine
	}
	')'
	]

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

AssertStatement:
	assert '(' Expression (, Expression)? ')' StatementTerminator

ImportStatement:
	import DottedName (as Identifier)? SelectiveImports? StatementTerminator
	import '(' Expression ')' (as Identifier)? SelectiveImports? StatementTerminator

SelectiveImports:
	: List(SelectiveImport)

SelectiveImport:
	Identifier (as Identifier)?

BlockStatement:
	{ Statement* }

ExpressionStatement:
	Expression StatementTerminator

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

VariableDeclaration:
	LocalVarDeclaration
	GlobalVarDeclaration

LocalVarDeclaration:
	local List(Identifier) (= ExpressionList)?

GlobalVarDeclaration:
	global List(Identifier) (= ExpressionList)?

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

ClassDeclaration:
	(local | global)? class Identifier (: List(Expression))? { ClassMember* }

ClassMember:
	Decorators? override? SimpleFunctionDeclaration
	Decorators? override? this FunctionBody
	Decorators? override? Identifier (= Expression)? StatementTerminator

NamespaceDeclaration:
	(local | global) namespace Identifier (: Expression)? { NamespaceMember* }

NamespaceMember:
	Decorators? SimpleFunctionDeclaration
	Decorators? Identifier (= Expression)? StatementTerminator

IfStatement:
	if '(' (local Identifier =)? Expression ')' Statement (else Statement)?

WhileStatement:
	while Identifier? '(' (local Identifier =)? Expression ')' Statement

DoWhileStatement:
	do Statement while Identifier? '(' Expression ')'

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

ForeachStatement:
	foreach Identifier? '(' List(Identifier) ; Expression (, Expression (, Expression)?)? ')' Statement

SwitchStatement:
	switch Identifier? '(' Expression ')' { List(CaseStatement) DefaultStatement? }

CaseStatement:
	case (List(Expression) | (Expression '..' Expression)) : Statement*

DefaultStatement:
	default : Statement*

ContinueStatement:
	continue Identifier? StatementTerminator

BreakStatement:
	break Identifier? StatementTerminator

ReturnStatement:
	return List(Expression)? StatementTerminator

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

ThrowStatement:
	throw Expression StatementTerminator

ScopeActionStatement:
	scope '(' (exit | success | failure) ')' Statement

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

Expression:
	ConditionalExpression

ConditionalExpression:
	LogicalConjExpression
	LogicalConjExpression '?' Expression : ConditionalExpression

LogicalConjExpression:
	OrExpression
	OrOrExpression
	AndAndExpression

OrOrExpression:
	OrOrExpression || OrExpression
	OrOrExpression or OrExpression

AndAndExpression:
	AndAndExpression && OrExpression
	AndAndExpression and OrExpression

OrExpression:
	XorExpression
	OrExpression '|' XorExpression

XorExpression:
	AndExpression
	XorExpression ^ AndExpression

AndExpression:
	CompareExpression
	AndExpression & CompareExpression

CompareExpression:
	ShiftExpression
	EqualExpression
	RelExpression

EqualExpression:
	ShiftExpression == ShiftExpression
	ShiftExpression != ShiftExpression
	ShiftExpression is ShiftExpression
	ShiftExpression ! is ShiftExpression
	ShiftExpression is not ShiftExpression

RelExpression:
	ShiftExpression < ShiftExpression
	ShiftExpression <= ShiftExpression
	ShiftExpression > ShiftExpression
	ShiftExpression >= ShiftExpression
	ShiftExpression <=> ShiftExpression
	ShiftExpression in ShiftExpression
	ShiftExpression ! in ShiftExpression
	ShiftExpression not in ShiftExpression

ShiftExpression:
	AddExpression
	ShiftExpression << AddExpression
	ShiftExpression >> AddExpression
	ShiftExpression >>> AddExpression

AddExpression:
	AsExpression
	AddExpression + AsExpression
	AddExpression - AsExpression
	AddExpression ~ AsExpression

AsExpression:
	MulExpression
	AsExpression as AsType

AsType:
	bool
	int
	float
	string

MulExpression:
	UnaryExpression
	MulExpression * UnaryExpression
	MulExpression / UnaryExpression
	MulExpression % UnaryExpression

UnaryExpression:
	PostfixExpression
	- UnaryExpression
	! UnaryExpression
	not UnaryExpression
	~ UnaryExpression
	# UnaryExpression

PostfixExpression:
	PrimaryExpression
	CallExpression
	PostfixExpression [ ]
	PostfixExpression [ Expression ]
	PostfixExpression [ Expression? '..' Expression? ]
	PostfixExpression . super
	DotExpression

DotExpression:
	PostfixExpression . (Identifier | '(' Expression ')')

CallExpression:
	PostfixExpression ArgumentsWith
	DotExpression ArgumentsWith

ArgumentsWith:
	Arguments
	'(' with Expression (, List(Expression))? ')'

Arguments:
	'(' List(Expression)? ')'
	$ List(Expression)

PrimaryExpression:
	Identifier
	this
	null
	true
	false
	vararg
	IntLiteral
	FloatLiteral
	StringLiteral
	: (Identifier | super | '(' Expression ')')
	function Identifier? FunctionBody
	\ Parameters ((-> Expression) | BlockStatement)
	'(' Expression ')'
	TableCtorExp
	ArrayLiteral
	yield '(' Arguments? ')'

ArrayLiteral:
	[ (Expression ,?)* ]
	[ Expression ForComprehension ]

TableCtorExp:
	{ (TableField ,?)* }
	{ PlainTableField ForComprehension }

TableField:
	Identifier = Expression
	PlainTableField
	SimpleFunctionDeclaration

PlainTableField:
	[ Expression ] = Expression

ForComprehension:
	foreach List(Identifier) ; Expression (, Expression (, Expression)?)? IfComprehension? ForComprehension?
	for Identifier (: | ;) Expression '..' Expression (, Expression)? IfComprehension? ForComprehension?

IfComprehension:
	if Expression
```