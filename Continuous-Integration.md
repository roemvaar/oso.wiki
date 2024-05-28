## Three steps:

### Lint

### Build

### Unit test

Test performed on the common code (run by all ports) and the port layer (hardware specific). Unit testing has certain limitations that make it less suitable to be performed on RTOS, it is difficult to do unit testing when there are so many inter dependencies on the system. Thus, integration test is better suited here.