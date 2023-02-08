**mC =  miniC = C inspired programming language**

(This wiki manual is highly inspired by the [Arduino Language Reference](https://www.arduino.cc/reference/en/))   

***

The mC programming language can be divided in three main parts: functions, variables and constants, and structure.   

## Functions

### Buildin functions

[system](./Buildin-functions#system)

[sleep](./Buildin-functions#sleep)

[output](./Buildin-functions#output)

[input](./Buildin-functions#input)

[sizeof](./Buildin-functions#sizeof)

### Memory library (mem.asm)

[memcpy](./Memory#memcpy)

[memset](./Memory#memcpy)

[memcmp](./Memory#memcmp)

### String library (string.asm)

[strcpy](./String#strcpy)

[strlen](./String#strlen)

[strcmp](./String#strcmp)

[strcat](./String#strcat)

[strpack](./String#strpack)

### Input/Output library (stdio.asm)

[putchar](./Input-Output#putchar)

[putstr](./Input-Output#putstr)

[putnum](./Input-Output#putnum)

[puthex](./Input-Output#puthex)

### Math library (math.asm)

[min](./Math#min)

[max](./Math#max)

### Standard library (stdlib.asm)

[itoa](./Stdlib#itoa)

[itoha](./Stdlib#itoha)

[halt](./Stdlib#halt)

--------------------------------------------------------------

## Variables and Constants

[var](./Variables-and-Constants#var)

[static](./Variables-and-Constants#static)

[const](./Variables-and-Constants#const)

[string](./Variables-and-Constants#string)

[character](./Variables-and-Constants#character)

[array](./Variables-and-Constants#array)

--------------------------------------------------------------

## Structure

### Control Structure

[break](./Control-Structure#break)

[continue](./Control-Structure#continue)

[else](./Control-Structure#else)

[for](./Control-Structure#for)

[goto](./Control-Structure#goto)

[if](./Control-Structure#if)

[return](./Control-Structure#return)

[while](./Control-Structure#while)

### Further Syntax

[import](./Further-Syntax#import)

[// (comment)](./Further-Syntax#comments)

[/* .. */ (comment)](./Further-Syntax#comments)

[; (semicolon)](./Further-Syntax#semicolon)

[{} (curly braces)](./Further-Syntax#curly-braces)

[\_asm\_ (inline assembler)](./Further-Syntax#_asm_-inline-assembler)

### Arithmetic Operators

[% (remainder)](./Arithmetic-Operators#-remainder)

[\* (multiplication)](./Arithmetic-Operators#-multiplication)

[\+ (addition)](./Arithmetic-Operators#-addition)

[\- (subtraction)](./Arithmetic-Operators#-subtraction)

[/ (division)](./Arithmetic-Operators#-division)

[= (assignment)](./Arithmetic-Operators#-assignment)

### Comparison Operators

[!= (not equal to)](./Comparison-Operators#-not-equal-to)

[< (less than)](./Comparison-Operators#-less-than)

[<= (less than or equal to)](./Comparison-Operators#-less-than-or-equal-to)

[\== (equal to)](./Comparison-Operators#-equal-to)

[\> (greater)](./Comparison-Operators#-greater)

[\>= (greater than or equal to)](https://github.com/joe7575/vm16/wiki/Comparison-Operators#-greater-than-or-equal-to)

### Boolean Operators

[and (logical and)](./Boolean-Operators#-and-logical-and)

[or (logical or)](./Boolean-Operators#-or-logical-or)

### Pointer Access Operators

[& (reference operator)](./Pointer-Access-Operators#-reference-operator)

[\* (dereference/value operator)](./Pointer-Access-Operators#-dereferencevalue-operator)

### Bitwise Operators

[& (bitwise and)](./Bitwise-Operators#-bitwise-and)

[\<< (bitshift left)](./Bitwise-Operators#-bitshift-left)

[\>> (bitshift right)](./Bitwise-Operators#-bitwise-and)

[^ (bitwise xor)](./Bitwise-Operators#-bitwise-xor)

[| (bitwise or)](./Bitwise-Operators#-bitwise-or)

[~ (bitwise not)](./Bitwise-Operators#-bitwise-not)

### Postfix Operators

[++ (increment)](./Postfix-Operators#-increment)

[/-- (decrement)](./Postfix-Operators#-decrement)

### Operator Precedence

[Operator Precedence](./Operator-Precedence)
