### itoa

```c
ptr = itoa(val, s)
```
`val` is the provided value, `s` is a pointer to the buffer for the result string. Th4e function returns the pointer the string.


**Example:**

```c
var buff[4];
...
putstr(itoa(123, buff));
```

