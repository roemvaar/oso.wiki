## Tasks

```c
int task_create(int priority, void (*task_code)(void));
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

## Interrupts

```c
int int_await_event(int event_id);
```

## Name Server Interface

```c
int server_register_as(const char *name);
int server_who_is(const char *name);
```

## Clock Server Interface

```c
int clk_time(int tid);
int clk_delay(int tid, int ticks);
int clk_delay_until(int tid, int ticks);
```

## Input/Output Server Interface

```c
int io_getc(int tid, int channel);
int io_putc(int tid, int channel, unsigned char ch);
```

For the full description of the programming interface, visit: [U Waterloo page](https://student.cs.uwaterloo.ca/~cs452/F23/assignments/kernel.html).