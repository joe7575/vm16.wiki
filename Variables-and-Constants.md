vm16 CPU registers are 16-bit wide. The CPU memory is also organized in 16-bit words. 8-bit addressing is not supported.
Therefore, the compiler does without different data types and uses the keyword `var` for all variables.

### var

The keyword `var` is used for the definition of each variable.
Variable definitions outside of a function are globally visible and can be used in all files of your program.
Variable definitions inside a function are only locally visible and get lost when the function ends or returns.
To avoid naming conflicts, global variables should be given names that are as unique as possible.

**Syntax:**

```
var myVar;           // Will be initialized with the value zero.
var Counter = 12;    // With initialization of the variable
```

**Examples:**

```c
var MaxVal = 32;

func main() {
  var i;

  for(i = 0; i < MaxVal; i++) {
    putnum(i);
  }
}
```

### const

The `const` keyword stands for constant. Constants are initialized with numbers and can't be changed (can be seen as "read-only" variables). 
To avoid magic numbers in your program define constants with meaningful names instead.
Constants can only be defines globally outside of a function.

```c
import "stdio.asm"

const MAX_VAL = 32;

func main() {
  var i;

  for(i = 0; i < MAX_VAL; i++) {
    putnum(i);
  }
}
```

### string

### character


- 16 bit chars
- zero termination
- see String