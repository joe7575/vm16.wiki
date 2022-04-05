### strcpy

Copies the string `src` into the array `dest`, including the terminating null word.

```c
strcpy(dst, src)
```

The function returns `dest`.


### strlen

Calculates and returns the length of the string `str` in words (without including the terminating null word itself).

```c
strlen(str)
```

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