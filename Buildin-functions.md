### system

The system function allows to call some higher level of functionality outside of the CPU. System calls are mod/computer dependent and thus can't be explained here.

```c
system(num, param1, param1)
```

`num` is the system call number. Depending on the system call number, additional parameters have to be passed. 


### sleep

Suspends the execution of the program until the time-out interval elapses. 

```c
sleep(ticks)
```

`ticks` is the time interval for which execution is to be suspended, in 100 milliseconds (or more, depending on the server time interval).

Example:

```c
sleep(10); // sleep one second
```

### output

Output a value to an external device, specified by the port number.

```c
output(port, value)
```

`port` port number. This value is mod/computer dependent.
`value` is the value to be output. Valid range is 0..65535

Example:

```c
output(0, 0x41 0x42);  // output the characters 'AB' on the programmer status line.
```

### input

Read a value from an external device, specified by the port number.

```c
value = input(port)
```

`port` is the port number. This value is mod/computer dependent.
The function returns the read input `value`.

Example:

```c
val = input(3);  // Read an input value from port #3.
```
