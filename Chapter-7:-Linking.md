## 7.1 Compiler Drivers

main.c -> main.i -> main.s -> main.o -> main

```bash
$ gcc -Og prog main.c sum.c
```

#### 1. cpp (C Preprocessor)
```
$ cpp [thoer arguments] main.c /tmp/main.i
```

#### 2. cc1 (C compiler)
```
$ cc1 /tmp/main.i -Og [other arguments] -o /tmp/main.s
```

#### 3. as (assembler)
```
$ as [other arguments] -o /tmp/main.o /tmp/main.s
```

#### 4. ld
```
$ ld -o prog [system object files and args] /tmp/main.o /tmp/sum.o
```

execute
```
$ ./prog
```


## 7.2 Static Linking

To build the executable, the linker must perform two main task:

_