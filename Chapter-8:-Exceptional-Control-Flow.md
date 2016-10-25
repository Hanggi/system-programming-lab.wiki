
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

#### Faults and Aborts
```
0           Divide error                 Fault
13          General protection fault     Fault
14          Page Fault                   Fault
18          Machine check                Abort
32~127      OS-defined exceptions        Interrupt or trap
128         system call                  Trap
129-255     OS-defined exceptions        Interrupt or trap
```

#### Linux/x86-64 System Calls
###### Linux system call come from /usr/include/sys/syscall.h

In IA32 system, system call pass from a trap named int _n_. _n_ may be one index of 256 exception table entry.   
In history, system call provided by 128 (0x80).

In Linux/IA32
> eax: system call number   
> ebx,ecx,edx,esi,edi,ebp up to 6 arbitrary arguments.

In x86-64
> %rax contains the syscall number   
> %rdi, %rsi, %rdx, %r10, %r8, %r9   
> On return from the system call, register %rcx and %r11 are destroyed, and %rax contains the return value.


## 8.2 Processes

The classic definition of a process is _an instance of a program in execution_.

Process provides to the application two key  abstractions:

* Logical control flow
* Private address space

#### 8.2.5 Context Switches

1. saves the context of the current process
2. restores the saved context of some previously preempted process
3. passes control to this newly restored process.

## 8.3 System Call Error Handling

When Unix system-level functions encounter an error, they typically return -1 and set the global integer variable errno to indicate what went wrong.

## 8.4 Process Control

#### Obtaining Process IDs
Each process has a unique positive(nonzero) process ID (PID)

```c
#include <sys/types.h>
#include <unistd.h>

pid_t getpid(void);
pid_t getppid(void);     // parent pid
```
return an integer value of type pid_t, which on Linux systems is defined in _types.h_ as an _int_.

#### Creating and Terminating Processes

Process is in one of three states:
 * _Running_:
 * _Stopped_:
 * _Terminated_:

```c
#include <stdlib.h>

void exit(int status);
```

A _parent process_ creates a new running _child process_ by calling the fork function.

```c
#include <sys/types.h>
#include <unistd.h>

pid_t fork(void);
```

#### 8.4.3 Reaping Child Processes

A terminated process that has not yet been reaped is called a _zombie_.

If a parent process terminates without reaping its zombie children, then the kernel arranges for the init process to reap them.

```c
#include <sys/types.h>
#include <sys/wait.h>

pid_t waitpid(pid_t pid, int *statusp, int options);
// Returns: PID of child of OK, 0 (if WNOHANG), or -1 on error

// Calling wait(&status) is equivalent to calling waitpid(-1, &status, 0);
pid_t wait(int *statusp);
// Returns: PID of child if OK or -1 on error
```

#### 8.4.4 Putting Processes to Sleep

The sleep function suspends a process for a specified period of time.
```c
#include <unistd.h>

unsigned int sleep(unsigned int secs);
// Returns: seconds left to sleep
```

The pause function puts the calling function to sleep until a signal is received by the process.
```c
#include <unistd.h>

int pause(void);
// Always returns -1
```

#### 8.4.5 Loading and Running Programs

```c
#include <unistd.h>

int execve(cont char *filename, const char *argv[], const char *envp[]);
// Does not return if OK; returns -1 on error
```

Linux provides several functions for manipulating the environment array:

```c
#include <stdlib.h>

// The __getenv__ function searches the environment array for a string _name=value_. If found, it returns a pointer to _value_; otherwise, it return NULL.
char *getenv(const char *name);
// Returns: pointer to name if it exists, NULL if no match.
```

unsetenv() deletes it and setenv() replaces _oldvalue_ with newvalue, but only if overwrite is nonzero.

If name does not exist, then setenv adds name=newvalue to the array.

```c
#include <stdlib.h>

int setenv(const char *name, const char * newvalue, int overwrite);
// Returns: 0 on success, -1 on error

void unsetenv(const char *name);
// Returns: nothing
```

## 8.5 Signal

A _signal_ is a small message that notifies a process that an event of some type has occurred in the system.

#### 8.5.1 Signal Terminology

The transfer of a signal to a destination process occurs in two distinct steps:   
1. _Sending a signal_   
2. _Receiving a signal_   

A signal that has been sent but not yet received is called a __pending signal__.

#### 8.5.2 Sending Signals

Unix systems provide a number of mechanisms for sending signals to processes. All of the mechanisms rely on the notion of a _process group_

##### Process Groups

The getpgrp function returns the process group ID of the current process.

```c
#include <unistd.h>

pid_t getpgrp(void);
// Returns: process group ID of calling process
```

A process can change the process group of itself or another process by using the setpgid function:

```c
#include <unistd.h>

int setpgid(pid_t, pid, pid_t pgid);
// Returns: 0 on success, -1 on error
```

##### Sending Signals with the /bin/kill Program

Sends signal 9(SIGKILL) to process 15213.

`$ /bin/kill -9 15213`

Sends a SIGKILL signal to every process in process group 15213. by send a negative PID

`$ /bin/kill -9 -15213`

##### Sending Signals with the kill function

Processes send signals to other processes (including themselves) by calling the _kill_ function.

```c
#include <sys/types.h>
#include <signal.h>

int kill(pid_t pid, int sig);
// Returns: 0 if OK, -1 on error
```

##### Sending Signals with the alarm Function

A process can send SIGALRM signals to itself by calling the alarm function.

```c
#include <unistd.h>

unsigned int alarm(unsigned int secs);
// Returns: remaining seconds of previous alarm, or 0 if no previous alarm.
```

#### 8.5.3 Receiving Signals

```c
#include <signal.h>
typedef void(*sighandler_t)(int)

sighandler_t signal(int signum, sighandler_t handler);
// Returns: pointer to previous handler if OK, SIG_ERR on error(does not set errno)
```

Example:

```c
#include ...

void sigint_handler(int sig) /* SIGINT handler */
{
    printf("Caught SIGINT!\n");
    exit(0);
}

int main()
{
    /* Install the SIGINT handler */
    if (signal(SIGINT, sigint_handler) == SIG_ERR)
        unix_error("signal error");

    pause(); // Wait for the receipt of a signal

    return 0;
}
```

#### 信号处理问题

* 待处理信号被阻塞
* 待处理信号不会排队等待
* 系统调用可以被中断

_不可以用信号来对其他进程中发生的事件计数。_

#### 可移植的信号处理

不同系统之间，信号处理语义的差异是Unix信号处理的一个缺陷。
为了处理这个问题，Posix标准定义了 sigaction 函数。

```c
#include <signal.h>

int sigaction(int signum, struct sigaction *act, struct sigaction *oldact);
```

当然最好用 Signal 封装一下。

```c
#include <signal.h>

int handler(int sig) { /* signal handler */ }

int main(int argc, char *argv[]) {
    struct sigaction sa;

    sa.sa_flags = 0;
    sigemptyset(&sa.sa_mask);
    sa.sa_handler = handler;

    if (sigaction(SIGINT, &sa, NULL) == -1) { /* error */ }
    ...
}
```

#### 8.5.4 Blocking and Unblocking Signals

```c
#include <signal.h>

int sigprocmask(int how, const sigset_t *set, sigset_t *oldset);
int sigemptyset(sigset_t *set);
int sigfillset(sigset_t *set);
int sigaddset(sigset_t *set, int signum);
int sigdelset(sigset_t *set, int signum);
// Returns: 0 if OK, -1 on error

int sigismember();
// Returns: 1 if member, 0 if not, 01 on error
```











