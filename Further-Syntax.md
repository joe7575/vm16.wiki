### import

### // (comment)

### ; (semicolon)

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
- For function `foo(a)`, parameter `a` is on stack position `[SP+1]`
- For the function `foo(a, b)`, the parameter `a` is on the stack position `[SP+2]` and the parameter `b` is on the stack position `[SP+1]`
- For the function `foo(a,b,c)`, the parameter `a` is on the stack position `[SP+3]`, the parameter `b` is on the stack position `[SP+2]` and the parameter `b ` is on stack position `[SP+1]`