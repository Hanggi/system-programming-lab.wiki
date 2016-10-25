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

#### Why Linkers?
> __Modularity__    
> - Program can be written as a collection of smaller source files, rather than one
monolithic mass.    
> - Can build libraries of common functions.    
>     
> __Efficiency__    
> * Time: Separate compilation    
>   * Change one source file, compile, and then relink.    
>   * No need to recompile other source files.    
> * Space: Libraries    
>   * Common functions can be aggregated into a single file...    
>   * Yet executable files and running memory images contain only code for the functions they actually use.

## 7.2 Static Linking

To build the executable, the linker must _perform two main task_:

step 1.__Symbol resolution:__ The purpose of symbol resolution is to associate each symbol reference with exactly one symbol _definition_.

> * Programs define and reference symbols (variables and functions):   
> * Symbol definitions are stored (by compiler) in symbol table.   
> * Linker associates each symbol reference with exactly one symbol definition.   

step 2.__Relocation:__ Compilers and assemblers generate code and data sections that start at address 0. The linker relocate these sections by associating a memory location with each symbol definition, and then modifying all of the references to those symbols so that they point to this memory location.

> * Merges separate code and data sections into single sections
> * Relocates symbols from their relative locations in the .o files to their final absolute memory locations in the executable.
> * Updates all references to these symbols to reflect their new positions.

## 7.3 Object Files

Object files come in three forms:

1. _Relocatable object file_: Contains binary code and data in a form that can be combined with other relocatable object files at compile time to create an executable object file.

 > * Contains code and data in a form that can be combined with other relocatable   
object files to form executable object file.   
 >   * Each .o file is produced from exactly one source (.c) file   
 
2. _Executable object file_: Contains binary code and data in a form that can be copied directly into memory and executed.

 > * Contains code and data in a form that can be copied directly into memory and
then executed.  

3. _Shared object file_: A special type of relocatable object file that can be loaded into memory and linked dynamically, at either load time or run time.

 > * Special type of relocatable object file that can be loaded into memory and linked dynamically, at either load time or run-time.   
 > * Called Dynamic Link Libraries (DLLs) by Windows   

__ELF__: Executable and Linkable Format.

> Standard binary format for object files.

## 7.4 Relocatable Object Files

Typical ELF relocatable object file.
```
ELF header          //
.text               //
.rodata             //
.data               //
.bss                //
.symtab             //
.rel.text           //
.rel.data           //
.debug              //
.line               //
.strtab             //
Section header table
```

## 7.5 Symbols and Symbol Tables

Each relocatable object module, _m_, has a symbol table that contains information about the symbols that are defined and referenced by _m_. In the context of a linker, there are three different kinds of symbols:

* _Global symbols:_

> Symbols defined by module m that can be referenced by other modules.   
> Example: non-static C functions and non-static global variables.

* _External:_

> Global symbols that are referenced by module m but defined by some
other module.   
> Example: declarations marked with the _external_ attribute.

* _Local symbols:_

> Symbols that are defined and referenced exclusively by module m.   
> Example: C functions and variables defined with the _static_ attribute.   
> Remember: local linker symbols are not local program variables!   


## 7.6 Symbol Resolution

Given this notion of strong and weak symbols, Linux linkers use the following rules for dealing with duplicate symbol names:

1. Multiple strong symbols with the same name are not allowed.   
2. Given a strong symbol and multiple weak symbols with the same name, choose the strong symbol.   
3. Given multiple weak symbols with the same name, choose any of the weak symbols.   


### 7.6.2 Linking with Static Libraries

To create a static library of these functions, we would use the _AR_ tool as follows:

```
$ gcc -c addvec.c multvec.c
$ ar rcs libvector.a addvec.o multvec.o
```
About AR:
```
$ ar t libxxx.a
显示库文件中有哪些目标文件，只显示名称。
$ ar tv libxxx.a
显示库文件中有哪些目标文件，显示文件名、时间、大小等详细信息。
$ nm -s libxxx.a
显示库文件中的索引表。
$ ranlib libxxx.a
为库文件创建索引表。
```

To build the executable, we would compile and link the input files main2.o and libvector.a:

```
$ gcc -c main2.c
$ gcc -static -o prog2c main2.o ./libvector.a
```

> * Static libraries (.a archive files)
>   * Concatenate related relocatable object files into a single file with an index
(called an archive).
>   * Enhance linker so that it tries to resolve unresolved external references by looking for the symbols in one or more archives.
>   * If an archive member file resolves reference, link it into the executable.


### 7.6.3 How Linkers Use Static Libraries to Resolve References

The ordering of libraries and object files on the command line is significant.


## 7.7 Relocation

Relocation consists of two steps:

1. _Relocating sections and symbol definitions_

2. _Relocating symbol references within sections_.

ELF defines 32 different relocation types, many quite arcane. We are concerned with only the two most basic relocation types:

* __R_X86_64_PC32__: Relocate a reference that uses a 32-bit PC-relative address.
* __R_X86_64_32__: Relocate a reference that uses a 32-bit absolute address.


## 7.8 Executable Object Files

```
ELF header
Segment header table (required for executables)
.text section
.rodata section
.data section
.bss section
.symtab section
.rel.txt section
.rel.data section
.debug section
Section header table
```

* Elf header
  * Word size, byte ordering, file type (.o, exec, .so),
machine type, etc.

* Segment header table
  * Page size, virtual addresses memory segments (sections), segment sizes.

* .text section
  * Code

* .rodata section
  * Read only data: jump tables, ...

* .data section
  * Initialized global variables

* .bss section
  * Uninitialized global variables
  * “Block Started by Symbol”
  * “Better Save Space”
  * Has section header but occupies no space

* .symtab section
  * Symbol table
  * Procedure and static variable names 
  * Section names and locations

* .rel.text section
  * Relocation info for .text section
  * Addresses of instructions that will need to be modified in the executable
  * Instructions for modifying.

* .rel.data section
  * Relocation info for .data section
  * Addresses of pointer data that will need to be modified in the merged executable
  
* .debug section
  * Info for symbolic debugging (gcc -g)
  * Section header table
  * Offsets and sizes of each section


## 7.10 Dynamic Linking with Shared Libraries

> * Static libraries have the following disadvantages:
>   * Duplication in the stored executables (every function need std libc)
>   * Duplication in the running executables
>   * Minor bug fixes of system libraries require each application to explicitly relink
> * Modern solution: Shared Libraries
>   * Object files that contain code and data that are loaded and linked into
an application dynamically, at either load-time or run-time
>   * Also called: dynamic link libraries, DLLs, .so files

(cont.)
>* Dynamic linking can occur when executable is first loaded and run (load-time linking).   
>  * Common case for Linux, handled automatically by the dynamic linker (ld-linux.so).   
>  * Standard C library (libc.so) usually dynamically linked.   
>* Dynamic linking can also occur after program has begun(run-time linking).   
>  * In Linux, this is done by calls to the dlopen() interface.   
>     * Distributing software.   
>     * High-performance web servers.   
>     * Runtime library interpositioning.   
>* Shared library routines can be shared by multiple processes.   
>  * More on this when we learn about virtual memory   