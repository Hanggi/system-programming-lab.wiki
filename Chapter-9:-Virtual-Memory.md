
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

## 9.10 Garbage Collection











