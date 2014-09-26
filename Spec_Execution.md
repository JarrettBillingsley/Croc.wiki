# Execution

This is a non-binding section of the specification; this is more for myself than anyone else, as I sometimes forget my rationale for adding certain opcodes or for implementing them a certain way. If you're curious how the reference VM works, though, read on.

## Instruction Format

The interpreter is the part of the Croc virtual machine which actually reads the bytecode and acts accordingly.  It uses a variable-length instruction format where each instruction is composed of anywhere between 1 and 5 shorts (16-bit integers). 

The first short always looks like this:

<table>
<tr><td>bits 7-15</td><td>bits 0-6</td></tr>
<tr><td>rd</td><td>Opcode</td></tr>
</table>

The lower 7 bits are the opcode, whose function is obvious. This means this instruction format supports up to 128 different opcodes, of which about 96 are currently used, so hopefully there shouldn't be any need for a change in format.

The upper 9 bits are the `rd` field, which can be interpreted either as a stack slot index or as an immediate. When it's a stack slot, it almost always functions as the destination of the operation, hence 'd'. Since it's 9 bits, this means you are limited to 512 stack slots -- 'this' (slot 0) plus 511 additional locals. It's unlikely you'll have that many locals.. right?

After the first short, an instruction may require between 0 and 4 additional shorts to encode all its parameters. Each additional short is interpreted as one of three things: an unsigned immediate, a signed immediate, or a tagged reg/const index (explained below).

### Immediates

If an additional short is treated as an unsigned immediate, it's simply an integer in the range [0 .. 65535].

If an additional short is treated as a signed immediate, it's an integer in the range [-32767 .. 32767]. **NOTE!** The smallest value is -32767, not -32768. -32768 is used internally by the codegen phase for stitching up jump targets.

### Tagged Reg/Const Indices

If an additional short is a "tagged reg/const index" (hereafter known as RC), the top bit determines whether the rest of the short is a stack slot index or an index into the function's constant table. If the top bit is 0:

<table>
<tr><td>15</td><td>14 through 9</td><td>8 through 0</td></tr>
<tr><td>0</td><td>000000</td><td>local index</td></tr>
</table>

If the top bit is 1:

<table>
<tr><td>15</td><td>14 through 0</td></tr>
<tr><td>1</td><td>constant index</td></tr>
</table>

Note that this limits you to 32,768 constants per function.. why would you ever need that many? Also, constant 0 is always the constant `null` since it's a very commonly-used value.

### Operand Notation

In the docs of the opcodes below, the operands are always listed rd first, then the additional shorts after. The operands are indicated with the following symbols.

<table>
<tr><td>`__`</td><td>Indicates that the operand is unused.</td></tr>
<tr><td>`rd`</td><td>For the `rd` field, means `rd` is used as a stack slot index.</td></tr>
<tr><td>`rdimm`</td><td>For the `rd` field, means `rd` is used as an immediate (always unsigned).</td></tr>
<tr><td>`rs`</td><td>Standard notation for the first additional short if it's used as an RC.</td></tr>
<tr><td>`rt`</td><td>Standard notation for the second additional short if it's used as an RC.</td></tr>
<tr><td>`imm`</td><td>Additional short used as a signed immediate. May also be `imm1` or `imm2` if there are multiple immediates.</td></tr>
<tr><td>`uimm`</td><td>Additional short used as an unsigned immediate. May also be `uimm1` or `uimm2` if there are multiple immediates.</td></tr>
</table>

## Opcodes

### ONE SHORT

#### `(__)`
* **`popeh`:**    pop EH frame
* **`endfinal`:**    rethrow any in-flight exception, or continue unwinding if doing so
* **`ret`:**         return
* **`checkparams`:** check params against param masks

#### `(rd)`
* **`inc`:**          rd++
* **`dec`:**          rd--
* **`varglen`:**      rd = #vararg
* **`newtab`:**       rd = {}
* **`close`:**        close open upvals down to and including rd
* **`objparamfail`:** give an error about parameter rd not being of an acceptable type

#### `(rdimm)`
* **`unwind`:** unwind rdimm number of EH frames

### TWO SHORTS

#### `(rd, rs)`
* **`addeq, subeq, muleq, diveq, modeq, andeq, oreq, xoreq, shleq, shreq, ushreq`:** rd op= rs
* **`neg, com, not`:**   rd = op rs
* **`mov`:**             rd = rs
* **`vargidx`:**         rd = vararg[rs]
* **`len`:**             rd = #rs
* **`lena`:**            #rd = rs
* **`append`:**          rd.append(rs)
* **`superof`:**         rd = rs.super
* **`customparamfail`:** give error message about parameter rd not satisfying the constraint whose name is in rs
* **`slice`:**           rd = rs[rs + 1 .. rs + 2]
* **`slicea`:**          rd[rd + 1 .. rd + 2] = rs
* **`asbool`:**          rd = rs as bool
* **`asint`:**           rd = rs as int
* **`asfloat`:**         rd = rs as float
* **`asstring`:**        rd = rs as string

#### `(rd, imm)`
* **`for`:**       prepare a numeric for loop with base register rd, then jump by imm
* **`forloop`:**   update a numeric for loop with base register rd, then jump by imm if we should keep going
* **`foreach`:**   prepare a foreach loop with base register rd, then jump by imm
* **`pushcatch`:** push EH catch frame with catch register rd and catch code offset of imm
* **`pushfinal`:** push EH finally frame with slot rd and finally code offset of imm

#### `(rd, uimm)`
* **`vararg`:**      regs[rd .. rd + uimm] = vararg
* **`saverets`:**    save uimm returns starting at rd
* **`vargslice`:**   regs[rd .. rd + uimm] = vararg[rd .. rd + 1]
* **`closure`:**     rd = newclosure(uimm)
* **`closurewenv`:** rd = newclosure(uimm, env: rd)
* **`newg`:**        newglobal(constTable[uimm]); setglobal(constTable[uimm], rd)
* **`getg`:**        rd = getglobal(constTable[uimm])
* **`setg`:**        setglobal(constTable[uimm], rd)
* **`getu`:**        rd = upvals[uimm]
* **`setu`:**        upvals[uimm] = rd
* **`newarr`:**      rd = array.new(constTable[uimm])
* **`namespacenp`:** rd = namespace constTable[uimm] : null {}

#### `(rdimm, rs)`
* **`throw`:**  throw the value in rs; rd == 0 means normal throw, rd == 1 means rethrow
* **`switch`:** switch on the value in rs using switch table index rd

#### `(rdimm, imm)`
* **`jmp`:** if rd == 1, jump by imm, otherwise no-op

### THREE SHORTS

#### `(rd, rs, rt)`
* **`add, sub, mul, div, mod, cmp3, and, or, xor, shl, shr, ushr`:** rd = rs op rt
* **`idx`:**    rd = rs[rt]
* **`idxa`:**   rd[rs] = rt
* **`in`:**     rd = rs in rt
* **`field`:**  rd = rs.(rt)
* **`fielda`:** rd.(rs) = rt

#### `(__, rs, rt)`
* **`vargidxa`:** vararg[rs] = rt

#### `(rd, rs, uimm)`
* **`cat`:**   rd = rs ~ rs + 1 ~ ... ~ rs + uimm
* **`cateq`:** rd ~= rs ~ rs + 1 ~ ... ~ rs + uimm

#### `(rd, rs, imm)`
* **`checkobjparam`:** `if(!isInstance(regs[rd]) || regs[rd] as rs) jump by imm`

#### `(rd, uimm, imm)`
* **`foreachloop`:** update the foreach loop with base reg rd and uimm indices, and if we should go again, jump by imm

#### `(rd, uimm1, uimm2)`
* **`call`:**     regs[rd .. rd + uimm2] = rd(regs[rd + 1 .. rd + uimm1])
* **`tcall`:**    return rd(regs[rd + 1 .. rd + uimm1]) // uimm2 is unused, but this makes codegen easier by not having to change the instruction's size
* **`yield`:**    regs[rd .. rd + uimm2] = yield(regs[rd .. rd + uimm1])
* **`setarray`:** rd.setBlock(uimm2, regs[rd + 1 .. rd + 1 + uimm1])

#### `(rd, uimm, rt)`
* **`namespace`:** rd = namespace constTable[uimm] : rt {}

#### `(rdimm, rs, imm)`
* **`istrue`:** if the truth value of rs matches the truth value in rd, jump by imm

### FOUR SHORTS

#### `(rdimm, rs, rt, imm)`
* **`cmp`:**    if rs <=> rt matches the comparison type in rd, jump by imm
* **`equals`:** if((rs == rt) == rd) jump by imm
* **`is`:**     if((rs is rt) == rd) jump by imm

#### `(__, rs, rt, imm)`
* **`swcmp`:** if(switchcmp(rs, rt)) jump by imm

#### `(rd, rs, rt, uimm)`
* **`addember`:** add field/method named rs to class in rd with value rt. uimm bit 0 is field(0)/method(1) and bit 1 is override or not.
* **`class`:** rd = class rs : (rt + 0, rt + 1 .. rt + uimm - 1) {}

### FIVE SHORTS

#### `(rd, rs, rt, uimm1, uimm2)`
* **`method`:**  rd is base reg, rs is object, rt is method name, uimm1 is number of params, uimm2 is number of expected returns.
* **`tmethod`:** same as above, but does a tailcall. uimm2 is unused, but this makes codegen easier
