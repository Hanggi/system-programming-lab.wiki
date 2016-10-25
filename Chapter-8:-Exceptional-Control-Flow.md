
## 8.1 Exceptions

__Exceptions__ are a form of exceptional control flow that are implemented partly by the hardware and partly by the operating system.

Each type of possible exception in a system is assigned a unique nonnegative integer __exception number__.

At system boot time (when the computer is reset or powered on), the operating system allocates and initializes a jump table called an __exception table__.

The exception number is an index into the exception table, whose starting address is contained in a special CPU register called the __exception table base register__.

----------------------------

Exceptions can be divided into four classes: _interrupts_, _traps_, _faults_, and _aborts_.

```
Interrupt     Async     Signal from I/O device              Always returns to next instruction
Trap          Sync      Intentional exception               Always returns to next instruction
Fault         Sync      Potentially recoverable error       Might return to current instruction
Abort         Sync      Nonrecoverable error                Never returns
```

Faults and Aborts
```
0           Divide error                 Fault
13          General protection fault     Fault
14          Page Fault                   Fault
18          Machine check                Abort
32~127      OS-defined exceptions        Interrupt or trap
128         system call                  Trap
129-255     OS-defined exceptions        Interrupt or trap
```
