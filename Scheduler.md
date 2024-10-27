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

## Scheduling - First Iteration (version 0.1):

1. After kernel startup `start_kernel` there is only one task in the system `init_task`.

2. The next step is to create the `first_user_task`, which will run a demo. This is the first task that is actually runnable.

3. Five priority levels are supported, from 0 to 4. We will use a "priority queue array".

```
#define PRIORITY_LEVELS 5
#define MAX_PRIORITY 0
#define MIN_PRIORITY (PRIORITY_LEVELS - 1)
```

4. Priority queue array: since each priority level will have its own queue, we need an array where each index represents a specific priority. For version 0.1, we will use a linked list based queue that will support the enqueuing and dequeuing.

4. Whenever there are no tasks available to run in neither ready queue we will run the `idle_task`.
are no tasks available to run on the system.
3. The maximum number of tasks (MAX_TASKS) are 64.
4. A fixed array of task descriptors, size of MAX_TASKS.
5. A fixed array of process stacks. Each process will have a stack.
6. Use round robin algorithm (FIFO).