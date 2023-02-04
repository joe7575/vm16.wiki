### import

The input instruction is used to incorporate further source files into the program. The syntax is:

```c
import "sys/stdio.asm"
import "sys/comm.c"
import "myfile.c"
```

The file extension ('c' or 'asm') must also be specified, as well as the pathname (like 'sys/' or 'lib/').
A program can be structured in several files. In this case the "main" file has to import the other files.

### // (comment)

The compiler support single line comments. All charactes after the "//" or comments and ignored by the compiler

```c
// this is a comment
func foo() { // this is also a comment
}
```

### ; (semicolon)

Like in C, each 
### {} (curly braces)

### \_asm\_ (inline assembler)

The compiler allows inline assembler.

Example for a function with ASM code.
```c
func time_slot(cycle) {
  _asm_ {
    move A, [SP+1]
    add  A, #1
    xor  A, [SP+1]
    msb  A, A
    dec  A
  }
}
```

- The return value must be provided in register `A` (the instruction `ret` is provided by the C function framework)
- For a function `foo(a)`, parameter `a` is on stack position `[SP+1]`
- For a function `foo(a, b)`, the parameter `a` is on the stack position `[SP+2]` and the parameter `b` is on the stack position `[SP+1]`
- For a function `foo(a,b,c)`, the parameter `a` is on the stack position `[SP+3]`, the parameter `b` is on the stack position `[SP+2]` and the parameter `b ` is on stack position `[SP+1]`