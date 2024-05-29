# 1. Memory Layout Planning

All data must be either static or on the stack. There is no heap and thus no dynamic memory allocation. **Total memory size:** Raspberry Pi 4b+ is available in 1GB, 2GB and 4GB of RAM. For simplification, we will consider that our device has 1GB of RAM.

## Kernel Memory

Reserve a portion of memory for the operating system kernel and its data structures.

The most important data structure in the kernel is the array of task descriptors (TaskDescriptor_t), which is allocated in the kernel memory during kernel initialization. Every existing task has a TaskDescriptor_t allocated to it. A TaskDescriptor_t includes

* A task identifier (tid), which is unique among all tasks,
* A pointer to the TaskDescriptor_t of the task that created it, its parent,
* The task’s priority,
* A pointer to the TaskDescriptor_t of the next task in the task’s ready queue,
* The task’s current run state, and
* The task’s current stack pointer

The remainder of the task’s state is saved either in the TD or on the stack. This includes
* The task’s return value,
* The task’s SPSR / CPSR
* Task context (general purpose registers)
