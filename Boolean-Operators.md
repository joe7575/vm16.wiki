### and (logical and)

### or (logical or)


Boolean Operators can be used in Conditions used in if, for, and while :

**Examples:**

```c
import "stdio.asm"

func main() {
  var a = 1;
  var b = 2;
  var i;

  if((a == 0) or (b == 2)) {
    putstr("ok");
  } else {
    putstr("error");
  }

  if((a == 1) and (b == 2)) {
    putstr("ok");
  } else {
    putstr("error");
  }

  for(i = 0; (i < 10) and (b == 2); i++) {
    putnum(i);
  }

  i = 10;
  while((i > 0) and (b == 2)) {
    putnum(i);
    i--;
  }
}
```
