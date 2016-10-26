
## 9.1 Physical and Virtual Addressing

The main memory of a computer system is organized as an array of M contiguous byte-size cells. Each byte has a unique _physical address (PA)_.

With virtual addressing, the CPU accesses main memory by generating a _virtual address (VA)_, which is converted to the appropriate physical address before being sent to main memory.

Dedicated hardware on the CPU chip called the memory management unit(MMU) translates virtual addresses on the fly, using a lookup table stored in main memory whose contests are managed by the operating system.

## 9.2 Address Spaces

## 9.3 VM as a Tool for Caching

At any point in time, the set of virtual pages is partitioned into three disjoint subsets:

* Unallocated
* Cached
* Uncached

#### 9.3.1 DRAM Cache Organization

#### 9.3.2 Page Tables

#### 9.3.3 Page Hits

#### 9.3.4 Page Faults

#### 9.3.5 Allocating Pages

#### 9.3.6 Locality to the Rescue Again

## 9.4 VM as a Tool for Memory Management

* Simplifying linking
* Simplifying loading
* Simplifying sharing
* Simplifying memory allocation

## 9.5 VM as a Toll for Memory Protection

## 9.6 Address Translation

A page hit:

step 1. The processor generates a virtual address and sends it to the MMU.   
step 2. The MMU generates the PTE address and requests it from the cache/main memory.   
step 3. The cache/main memory returns the PTE to the MMU.   
step 4. The MMU constructs the physical address and sends it to the cache/main memory.   
step 5. The cache/main memory returns the requested data word to the processor.   

A page fault

step 1 to 3. The same.   
step 4. The valid bit in the PTE is zero, so the MMU triggers an exception, which transfers control in the CPU to a page fault exception handler in the operating system kernel.   
step 5. The fault handler identifies a victim page in physical memory, and if that page has been modified, pages it out to disk.   
step 6. The fault handler pages in the new page and updates the PTE in memory.   
step 7. The fault handler returns to the original process, causing the faulting instruction to be restarted.   

## 9.10 Garbage Collection

## 9.11 Common Memory-Related Bugs in C Programs

#### 9.11.1 Dereferencing Bad Pointers 间接引用坏指针

#### 9.11.2 Reading Uninitialized Memory 读未初始化的存储器

malloc 没有初始化指针，calloc才会初始化指针。

#### 9.11.3 Allowing Stack Buffer Overflows 允许栈缓冲区溢出

#### 9.11.4 Assuming That Pointers and the Objects They Point to Are the Same Size 以为指针和它们指向的对象是相同大小的

#### 9.11.5 Making Off-by-One Errors 造成错位错误

#### 9.11.6 Referencing a Pointer Instead of the Object It Points To 引用指针，而不是它所指向的对象

#### 9.11.7 Misunderstanding Pointer Arithmetic 误解指针运算

#### 9.11.8 Referencing Nonexistent Variables 引用不存在的变量

#### 9.11.9 Referencing Data in Free Heap Blocks 引用空闲堆块中的数据

#### 9.11.10 Introducing Memory Leaks 引起存储器泄漏















