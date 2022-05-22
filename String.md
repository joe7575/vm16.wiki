Strings are a sequence of characters. This is a string: `"Hello world"`. Strings start and end with a double quote and are automatically zero terminated. (Strings have to be zero terminated. The zero character ('\0') marks the end of the string)

**Please note: The CPU does not support 8-bit characters. Therefore, up to 2 characters are always stored in a word. The length of the string "test" is two words, the length of the string "hello" is 3 words.**

A character is an 8 bit value. Character are limited to the ASCII character set.
By means of octal escape sequences you can store any binary data into a string. This is typically used for command/communication purposes.
Escape sequences start with a backslash ('\\') followed by three digits:

```lua
var s1 = "\001\002\003";   // corresponds to: arr[3] = {1, 2, 3};
```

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

func foo() {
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

func foo() {
  putstr("Length of s = ");
  putnum(strlen(s));
  return;
}
```