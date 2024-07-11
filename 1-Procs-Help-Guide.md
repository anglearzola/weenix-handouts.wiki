1. ## What is a Process?
- A Process is an instance of a computer program. Processes contain various threads (one thread in the case of Weenix) as well as various metadata: executable code (the program itself), the Process ID, the process state, virtual memory (stack, heap, text, data), register state, and references to children processes. This might sound a bit scary, so we'll walk through each of these components one-by-one.
### What is a Thread?
- A thread is the smallest unit of execution. They execute the code you write. In operating systems, processes typically have multiple threads associated with each process. However, in Weenix, we've decided to only include one thread per process to make life simpler. You will notice throughout Procs that threads are referenced inside of lists: see proc.h and kthread.h for more details. However, these processes will only have one thread associated with them at any given time. 
### What is a Process ID?
- A Process ID (PID) is how processes are identified within Weenix. A PID of 0 is the idle process and a PID of 1 is the init process. We'll cover more about these two processes later. After 0 and 1, all processes are labeled sequentially, like 2, 3, and 4. 
### What is Process State?
- Processes can be in two states: PROC_RUNNING and PROC_DEAD. A running process is a process whose thread is running, whereas a dead process is a process whose thread has exited. Look at Thread State for more information.
### What is Thread State?
- In kthread.h, you'll notice that there are six kthread_state_ts: KT_NO_STATE, KT_ON_CPU, KT_RUNNABLE, KT_SLEEP, KT_SLEEP_CANCELLABLE, and KT_EXITED. 
1. KT_NO_STATE is an illegal state; if your thread is in state KT_NO_STATE, then something's gone wrong. 
2. If your thread is in the state KT_ON_CPU, then the thread is currently running. 
3. If your thread is in the state KT_RUNNABLE, then the thread is not currently running but is in line to get a turn on the CPU. 
4. If your thread is in the state KT_SLEEP, then the thread is blocked indefinitely. Threads could be in the state KT_SLEEP if they're, say, waiting for a mutex: any event that is in KT_SLEEP will not be asleep until the event that it's waiting on is finished. 
5. If your thread is in the state KT_SLEEP_CANCELLABLE, then the thread is blocked indefinitely but can be interrupted. For example, a thread might be in the state KT_SLEEP_CANCELLABLE if there are no new characters to be read from the line discipline's buffer (don't worry if this doesn't make sense, we'll cover this in Drivers). 
6. Finally, a thread will be exited when it finishes execution. Note that in Weenix, if a thread finishes execution, it's parent process will also have finished execution since Weenix processes only have one thread. So, when a kthread exits, it will notify its parent process, who will then clean up the process. 
### What is Virtual Memory?
- Virtual Memory is covered a lot more in depth in the VM Help Guide. For now, just know that that's where the stack, heap, executable code, and various other data reside. 
### What is Register State?
- Again, this is covered a lot more in depth in the VM Help Guide, particularly the section about fork(). 
## Data Structures
- In this assignment, you'll mainly be implementing processes, drivers, and the scheduling systems surrounding them. 
### Processes (procs.h)
- Contains metadata like the process ID, the process name, the associated thread, exit status, process state, etc. We highly recommend familiarizing yourself with procs.h before the assignment. Don't worry if some of the fields don't make sense; you'll be constantly updating your procs code as your Weenix becomes more sophisticated. 
### Threads (kthread.h)
- Contains a thread's return value, state, owned mutexes, etc. Like Procs, we highly recommend familiarizing yourself with kthread.h before the assignment. Again, don't worry if some of the fields don't make sense; you'll be updating your kthreads code in VM soon enough.
### Mutexes (kmutex.h)
- Contains the queue of threads that are waiting to obtain the mutex and a reference to the current holder of the mutex. Although you will not have to implement mutexes as part of Procs, it is crucial that you understand how mutexes work in conjunction with processes and threads.
## Macros and Flags
### Helpful Macros
- PROC_RUNNING, PROC_DEAD: see "What is Process State?"
- KT_NO_STATE, KT_ON_CPU, KT_RUNNABLE, KT_SLEEP, KT_SLEEP_CANCELLABLE, KT_EXITED: see "What is Thread State?" 
## To-Dos and To-Donts
### What is completed for you? 
- Mutexes
- Initialization of the Idle Process (PID 0)
- Destruction of Processes (proc_destroy in proc.c)
- Context Switching (core_switch in sched.c)
### What do you have to complete?
- The bulk of proc.c (process creation, cleanup, killing, and waitpid)
- The bulk of kthread.c (thread creation, destruction, and cancelling. Don't worry about kthread_clone). 
- Scheduling in sched.c (thread switching, making threads runnable, cancelling threads, putting threads to a (cancellable) sleep)
## do_waitpid
This function may not seem too hard conceptually but you'll want to make sure that this function works. A broken do_waitpid will result in a lot of other broken functions. 
- At a high level, do_waitpid is a function that waits for a child process of the current process to exit. 
- In order to make sure that the current process is notified when a child process exits, we can use sched_sleep_on. Think of the current process as sleeping on the child process.
- What should we do with an exited process? Destroy it, right?
- Make sure to break up do_waitpid into two cases. If we wait for any process to exit (PID == -1), then we should just keep looking for a process until we find one that's exited. Otherwise, we should look for a process with the specified PID.
- Again, make sure to test this function thoroughly! 
## Testing
A crucial but often overlooked part of software development is testing. Make sure to develop a particularly thorough test suite for Procs. Here are some things you might want to test:
- Running several processes and threads concurrently. 
- Processes and threads exit cleanly.
- Exiting your kernel using proc_kill_all versus letting threads terminate manually. 
- Processes' interactions with mutexes
- Cleaning up of child processes. 
- Cancellation of processes.
- Waiting on child processes.
## Debugging
- We've provided proc_info in proc.c as a means to print process metadata to the terminal. 
- We've also provided proc_list_info in proc.c as a means to print metadata regarding a processes' children.
- Use the `dbg` macro to print any information to the terminal. For this assignment, you will want to use `DBG_PROC`, i.e. `dbg(DBG_PROC, "Process %d exited", curpoc->p_pid)`
## FAQs
- What should I see in the QEMU window after finishing Procs?
	- For now, a blank screen. Things will appear on the QEMU window after Drivers
	- Make sure your editor terminal doesn't have any errors though!
- That's a lot of code. Where should I start?
	- Start by reading through proc.h, kthread.h, sched.h, and kmutex.h
	- Then work through proc.c, kthread.c, and sched.c in that order.
- Why is Weenix shutting down early?
        - Make sure you have a while loop in `initproc_run()` that waits `(do_waitpid())` until there are no more child processes before returning.

