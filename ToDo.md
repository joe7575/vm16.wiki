### strlen

The function calculates the length of a given string.

```c
strlen(s)
```

`s` is the string. The function returns its length in words.

**Example:**

```c
import "stdio.asm"
import "string.asm"

val s = "Hello world!"

func main() {
  putchar("Length of s = ");
  putnum(strlen(s));
}
```

--------------------

min und max Funktionen als math lib