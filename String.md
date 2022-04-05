### strcpy

Copies the string `src` into the array `dest`, including the terminating null word.

```c
strcpy(dst, src)
```

The function returns `dest`.

**Example:**

```c
import "stdio.asm"
import "string.asm"

var s = "Hello world!";
var arr[7];

func main() {
  strcpy(arr, s);
  putstr(arr);
}
```

### strlen

Calculates and returns the length of the string `str` in words (without including the terminating null word itself).

```c
strlen(str)
```

**Example:**

```c
import "stdio.asm"
import "string.asm"

var s = "Hello world!";

func main() {
  putstr("Length of s = ");
  putnum(strlen(s));
}
```