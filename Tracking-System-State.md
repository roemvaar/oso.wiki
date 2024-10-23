# Tracking System State

In this page we will examine how the system state changes over time. This page describes the sequence of events that happen from system startup to the time of the execution of the first user space task.

1. `boot.S` tells the processor to start running the `kmain`.

2. `kmain` creates the `init` task.

3. `kmain` calls the first user space application `first_user_task`.

