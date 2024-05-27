## Tasks

```c
int task_create(int priority, void (*function)());
int task_tid();
int task_parent_tid();
void task_yield();
void task_exit();
```