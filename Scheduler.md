The scheduler is the subsystem that manages tasks.

## Timeline

1. Task T1 is running
2. Exception occurs, context switch from T1 to kernel
3. Kernel runs, decides which task should run next (say T2)
4. Kernel returns from exception, context switch from kernel to T2