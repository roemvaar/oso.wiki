The scheduler is the subsystem that manages tasks.

## Who calls `schedule`?

There are different scenarios that can invoke the `schedule` function. The main goal of schedule is to select which task will run on the processor, it can be a new task or a `current` task can continue running on the processor.

These scenarios are:

* The `current` task calls the `task_yield` system call.
* The `current` task calls the `task_exit` system call.
* The `current` task calls `task_create` system call.
* A hardware device interrupts the processor, e.g., a timer interrupt.
<!--- * An exception of a task that woke up -->

## Timeline

1. Task T1 is running
2. Exception occurs, context switch from T1 to kernel
3. Kernel runs, decides which task should run next (say T2)
4. Kernel returns from exception, context switch from kernel to T2