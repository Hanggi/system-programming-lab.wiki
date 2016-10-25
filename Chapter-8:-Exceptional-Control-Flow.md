
## 8.1 Exceptions

__Exceptions__ are a form of exceptional control flow that are implemented partly by the hardware and partly by the operating system.

Each type of possible exception in a system is assigned a unique nonnegative integer _exception number_.

At system boot time (when the computer is reset or powered on), the operating system allocates and initializes a jump table called an _exception table_.

The exception number is an index into the exception table, whose starting address is contained in a special CPU register called the _exception table base register_.