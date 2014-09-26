# Lexical

The lexical phase splits the input source text into a stream of tokens. This phase finds and rejects illegal characters and malformed tokens.

Croc source text can be in ASCII (not extended ASCII, normal 7-bit ASCII) or UTF-8. Since ASCII is a proper subset of UTF-8, a Croc compiler can simply read all source code as UTF-8.

## Shebang

Croc source files are allowed to begin their first line with what's called a 'shebang', which is a pound sign immediately followed by an exclamation point: `#!`. This is commonly used to allow script files to be associated with a host program which runs them. You can use `croci` as the script host for Croc scripts.

The shebang must be at the very beginning of the file -- the first and second characters (after any BOMs). All text up to and including the end of the shebang line will be ignored. It counts as a line, but is ignored by the compiler as if it were a comment.

## Whitespace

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
```

Whitespace is generally ignored by Croc. There is one exception. The EndOfLine element is one of the possible statement terminators (see the [Statements](Spec_Statements) section for information). However, an EndOfLine is not always interpreted as such, and may be ignored, such as if it comes in the middle of an expression or statement.

## End of File

```
EOF:
	<physical end of file>
	\0
```

The Croc lexer will stop lexing when it reaches the actual end of the file, or when it hits a null character.

## Comments

```
Comment:
	// Character* EndOfLine
	NestedComment

NestedComment:
	/* (Character | NestedComment)* */
```

There are two types of comments in Croc: C++-style line comments, and block comments. The block comments look like C-style block comments, but unlike in C, they can be nested. Nesting comments can be nested arbitrarily deep.

## Line Pragmas

```
LinePragma:
	//#line (' ' | \t)+ Decimal ((' ' | \t)+ " Character* ")? EndOfLine
```

A line pragma is a specially-formed comment which holds significance to the Croc lexer. Being a comment, it is not translated into a token and therefore does not affect parsing. What it does affect is the line number, and optionally the filename, of the tokens that follows the pragma.

It's often useful to change the line (and possibly the filename) when Croc code has been generated in some way, or if it's embedded inside a host source file, or something like that. The form of the line pragma is very strict. The new line number and filename take effect on the **next physical line** after the line pragma. So for instance:

```croc
// suppose this is line 10.
foo() // line 11.
//#line 45
bar() // this is now reported as being on line 45 of the same file.
// The next line will be line 47, despite there being a line pragma at the end of it.
baz() //#line 68 "somethingelse.croc"
quux() // this is now reported as being on line 68 of somethingelse.croc.
```

## Tokens

```
Token:
	Identifier
	Keyword
	StringLiteral
	IntLiteral
	FloatLiteral
	Symbol
	EOF
```

These are all the actual meaningful tokens that comprise a Croc program.

## Symbols

```
Symbol:
	+ | += | ++ | - | -= | -- | ~ | ~= | * | *= | / | /= | % | %=
	< | <= | <=> | << | <<= | > | >= | >> | >>= | >>> | >>>=
	& | &= | && | '|' | |= | || | ^ | ^= | = | == | ? | ?=
	. | '..' | ! | != | '(' | ')' | [ | ] | { | } | : | ,
	; | # | \ | -> | $ | @
```

The meanings of these symbols will be explained in subsequent sections of the specification.

## Identifiers
```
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
```

Identifiers can be any length, must start with a letter or underscore, and contain letters, underscores, digits, and the exclamation point ("bang"). The allowance of bang in identifiers is a little unusual for a C-style language, but it's completely unambiguous (as bang can't appear inside expressions, only at the beginning). It was borrowed from Ruby, and is conventionally used to mark alternate versions of methods which do something "dangerous".

## Keywords
```
Keyword:
	and | as | assert | break | case | catch | class | continue | default | do | else
	false | finally | for | foreach | function | global | if | import | in | is | local
	module | namespace | not | null | or | override | return | scope | super | switch
	this | throw | true | try | vararg | while | with | yield
```

Keywords are identifiers which are reserved and cannot be used as user-defined names. The meanings of the keywords will be explained in subsequent sections of the specification.

## String Literals
```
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
```

Strings are multi-line, can be either single- or double-quoted, and non-verbatim strings can contain escape sequences. Most of the escape sequences are the same as in other C-style languages.

`\x` allows you to write a single ASCII character as a two-digit hexadecimal number. Since it's ASCII, numbers greater than 7F are disallowed.

`\u` and `\U` allow you to write a single Unicode codepoint as a four- or eight-digit hexadecimal number. In this way you can specify exact characters without having to type them into the source code, which is necessary for ASCII source and for many text editors. All Unicode codepoints must be valid; no invalid codepoints (surrogates, noncharacters, reserved codepoints, or out-of-range codepoints) are allowed.

The final escape sequence allows you to write a single ASCII character as a one-, two-, or three-digit *decimal* number. This is in contrast to many other C-style languages, which confusingly use octal as the base for such escape sequences. Again, numbers greater than 127 are disallowed.

```
VerbatimString:
	@" (Character | EndOfLine | "")* "
	@' (Character | EndOfLine | '')* '
	@` (Character | EndOfLine | ``)* `
```

Verbatim strings do not perform character escaping. So you can write `@"this \is \a \string" and the backslashes will not be interpreted as escape characters and will instead be included in the string data verbatim. There's actually one escaping rule that verbatim string literals have: they are allowed to contain doubled-up quotes, in order to embed a quote within the string. Notice that there are three kinds of quotes a verbatim string can use: double quotes, single quotes, and backticks. Example:

```croc
@"He said, ""come here!""" // same as the non-verbatim string literal "He said, \"come here!\""
@`This is a ``thing'.` // same as the non-verbatim string literal "this is a `thing'."
```

## Integer Literals
```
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
```

There are three kinds of integer literals: decimal, binary, and hexadecimal. Decimal and hexadecimal are similar to other C-style languages. Binary literals follow the pattern of hexadecimal literals. One thing Croc does allow is the use of underscores within numeric literals, which you can use for digit grouping to make larger literals more readable:

```croc
local x = 0x4FE3_552C
local o_o = 0_0 // it's just 0.. nothing to be shocked about!
```

## Floating-Point Literals
```
FloatLiteral:
	Integer Decimal? Exponent?

Integer:
	DecimalDigit (DecimalDigit | _)*

Decimal:
	. (DecimalDigit | _)+

Exponent:
	(e | E) (+ | -)? (DecimalDigit | _)+
```

Very similar to most other C-style languages, though again with the allowance of underscores within literals to ease readability.