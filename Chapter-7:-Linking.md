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

To build the executable, the linker must _perform two main task_:

step 1.__Symbol resolution:__ The purpose of symbol resolution is to associate each symbol reference with exactly one symbol _definition_.

step 2.__Relocation:__ Compilers and assemblers generate code and data sections that start at address 0. The linker relocate these sections by associating a memory location with each symbol definition, and then modifying all of the references to those symbols so that they point to this memory location.

## 7.3 Object Files

Object files come in three forms:

1. _Relocatable object file_: Contains binary code and data in a form that can be combined with other relocatable object files at compile time to create an executable object file.

2. _Executable object file_: Contains binary code and data in a form that can be copied directly into memory and executed.

3. _Shared object file_: A special type of relocatable object file that can be loaded into memory and linked dynamically, at either load time or run time.

ELF: Executable and Linkable Format.


## 7.4 Relocatable Object Files

```
ELF header
.text
.rodata
.data
.bss
.symtab
.rel.text
.rel.data
.debug
.line
.strtab
Section header table
```

## 7.5 Symbols and Symbol Tables

Each relocatable object module, _m_, has a symbol table that contains information about the symbols that are defined and referenced by _m_. In the context of a linker, there are three different kinds of symbols:

* _Global symbols:_
* _External:_
* _Local symbols:_


## 7.6 Symbol Resolution

Given this notion of strong and weak symbols, Linux linkers use the following rules for dealing with duplicate symbol names:

     1) Multiple strong symbols with the same name are not allowed.   
     2) Given a strong symbol and multiple weak symbols with the same name, choose the strong symbol.   
     3) Given multiple weak symbols with the same name, choose any of the weak symbols.   