# Memory

OSo does not support dynamic memory allocation, it manages task
descriptors using static memory. This means, a fixed-size pool of
task descriptors is used, and `get_free_task_descriptor()` function
finds an available slot from that pool when a new task is created.

A process has a program state defined by underlying machine registers
and the contents of the memory it can access.

The memory of a process can normally be classified into five categories:

* Code (the program being executed)
* Read-only static data
* Writable static data
* The heap
* The stack

A process MUST always have some code and a stack, but need not have any
of the other categories of memory.

## The Stack

The stack is a contiguous area of memory that may be used for storage for
local variables and for additional arguments to subroutines when there are
insufficient argument register available.

The stack implementation is full-descending.

# Physical Memory Management

## Memory Layout Planning

All data must be either static or on the stack. There is no heap and thus no dynamic memory allocation. 

**Total memory size:** Raspberry Pi 4b+ is available in 1GB, 2GB and 4GB of RAM. For simplification, we will consider that our device has 1GB of RAM.

### Kernel Memory

Reserve a portion of memory for the operating system kernel and its data structures.

The most important data structure in the kernel is the `task_structs` array, a static array of `task_struct` task descriptors, which is allocated in the kernel memory during kernel initialization. Every existing task has a `task_struct` allocated to it. A `task_struct` includes

* A task identifier (tid), which is unique among all tasks,
* A pointer to the `task_struct` of the task that created it, its parent,
* The task’s priority,
* A pointer to the `task_struct` of the next task in the task’s ready queue,
* The task’s current run state, and
* The task’s current stack pointer

The remainder of the task’s state is saved either in the task descriptor or on the stack. This includes

* The task’s return value,
* The task’s SPSR / CPSR
* Task context (general purpose registers)

### User Memory

Divide the remaining memory among user tasks.

* Allocate space for **stacks** for each task within the user space.
* There is no heap and thus no dynamic memory allocation.

### Reserved Regions

This memory can not be used either by the kernel or the user tasks because it is required by the system to operate correctly. Some features that need this memory are:

* Proprietary boot up
* Memory-mapped I/O (MMIO)
* Peripherals


```
------------------- 1GB (RAM size)
                  |
                  |
Process n-1       |
                  |
                  |
------------------- 1GB - Frame Size
.                 |
.                 |
.                 |
------------------- 0x8000_0000 + KernelSize + 2*Frame Size (frame pointer?)
                  |
                  |
Process 1         |
                  |
------------------- 0x8000_0000 + Kernel Size + Frame Size
                  |
                  |
Process 0         |
(init_task)       |
                  |
                  |
------------------- 0x8000_0000 + Kernel Size
                  |
                  |
                  |
Kernel            |
                  |
                  |
                  |
------------------- 0x8000_0000
Reserved for RPi4 |
------------------- 0x0000_0000
```

Figure 1. Memory Layout

The system will support n tasks:
    * From 0 to n - 1
    * Each task frame will be XXMB bigs
    * Some fixed tasks will be created at the beginning
        * init_task - parent to all tasks, first entry point to user space

Each process frame will contain:
    * TaskStruct
        * CPU context
            * general-purpose registers
            * stack pointer
            * frame pointer
    * Task
