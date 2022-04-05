### strcpy

Copies the string `src` into the array `dest`, including the terminating null character/word.

```c
strcpy(dst, src)
```

The function returns `dest`.


### strlen

Calculates and returns the length of the string `str`.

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