**Please note: The CPU does not support 8-bit characters. Therefore, up to 2 characters are always stored in a word. The length of the string "test" is two words, the length of the string "hello" is 3 words.**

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
  return;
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
  return;
}
```