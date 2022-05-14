### break

`break` is used to exit from a `for` or `while` loop, bypassing the normal loop condition.

**Example:**

```c
  while(1){
    if(input(1) == 1) {
      output(1, idx);
      idx = (idx + 1) % 64;
    } else {
      break; // exit the loop
    }
    sleep(2);
  }
```

---------------------

### continue

`continue` skips the rest of the current iteration of a `for` or `while` loop. It continues by checking the conditional expression of the loop, and proceeding with any subsequent iterations.

**Example:**

The following code outputs the string "i > 2" only if the value of i > 2.

```c
  for(i = 0; i < 5; i++) {
      if(i < 3) {
        continue;
      }
      putstr("i > 2");
    }
  }
```

-------------------------

### else

The `if…​else` allows greater control over the flow of code than the basic `if` statement. An `else` block will be executed if the condition in the `if` statement results in false. The `else` can proceed another `if` test, so that multiple, mutually exclusive tests can be run at the same time.

Each test will proceed to the next one until a true test is encountered. When a true test is found, its associated block of code is run, and the program then skips to the line following the entire if/else construction. If no test proves to be true, the default else block is executed, if one is present, and sets the default behavior.

Note that an else if block may be used with or without a terminating else block and vice versa. An unlimited number of such else if branches are allowed.

**Syntax:**

```c
if (condition1) {
  // do Thing A
}
else if (condition2) {
  // do Thing B
}
else {
  // do Thing C
}
```

--------------------------

### for

**Example:**

```c
```

------------------------

### goto

**Example:**

```c
```

-------------------------

### if

**Example:**

```c
```

---------------------------

### return

**Example:**

```c
```

-----------------------

### while

**Example:**

```c
```

