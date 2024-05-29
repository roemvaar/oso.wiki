## Tasks

```c
int task_create(int priority, void (*function)());
int task_tid();
int task_parent_tid();
void task_yield();
void task_exit();
```

## Message Passing

```c
int msg_send(int tid, const char *msg, int msg_len, char *reply, int rp_len);
int msg_receive(int *tid, char *msg, int msg_len);
int msg_reply(int tid, const char *reply, int rp_len);
```

For the full description of the programming interface, visit: [U Waterloo page](https://student.cs.uwaterloo.ca/~cs452/F23/assignments/kernel.html).