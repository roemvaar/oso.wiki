The scheduler is the subsystem that manages tasks. Kernel's main responsibilities include task creation, task scheduling, and task termination.

## Timeline

1. Task T1 is running
2. Exception occurs, context switch from T1 to kernel
3. Kernel runs, decides which task should run next (say T2)
4. Kernel returns from exception, context switch from kernel to T2