## What is a Process?
- A Process is an instance of a computer program. Processes contain various threads (one thread in the case of Weenix) as well as various metadata: executable code (the program itself), the Process ID, the process state, virtual memory (stack, heap, text, data), register state, and references to children processes. This might sound a bit scary, so we'll walk through each of these components one-by-one.
### What is a Thread?
- A thread is the smallest unit of execution. They execute the code you write. 
### What is a Process ID?
- A Process ID (PID) is how processes are identified within Weenix. A PID of 0 is the idle process and a PID of 1 is the init process. We'll cover more about these two processes later. After 0 and 1, all processes are labeled sequentially.
### What is a Process State?
### What is Virtual Memory?
- Virtual Memory is covered a lot more in depth in the VM Help Guide. For now, just know that that's where the stack, heap, executable code, and various other data reside. 
### What is Register State?
- Again, this is covered a lot more in depth in the VM Help Guide, particularly the section about fork(). 
## Data Structures