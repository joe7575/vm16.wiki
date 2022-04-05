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

Text string have to be written in quotation marks, like `"Hello"`. Strings are always null-terminated. 
A variable becomes a string (or rather, a pointer to a string) by string assignment.
That means not the string itself, but the address of the string is stored in the variable.

**Examples:**

```c
import "stdio.asm"

var str1 = "Hello1";

func main() {
  var str2 = "Hello2";

  putstr(str1);
  putstr("  ");
  putstr(str2);
}
```

**Please note: The CPU does not support 8-bit characters. Therefore, up to 2 characters are always stored in a word. The length of the string "test" is two words, the length of the string "hello" is 3 words.**

(see [String](./String) for functions to manipulate strings and arrays)

### character

Since variables are always 16 bits in size, one or two characters can be stored in a variable. Characters have to be written in single quotes, like `'A'` or `'BC'`.

**Examples:**

```c
import "stdio.asm"

var ch1 = 'He';

func main() {
  var ch2 = 'll';

  putchar(ch1);
  putchar(ch2);
  putchar('o');
}
```