# Getting Started (1)
- Normally, this is at the end of the help guides. However, it's at the start of this project to emphasize some important points
	- First, this will be a challenging project. It will produce a lot of frustration and you will spend a lot of time debugging. However, you have a lot of resources at your disposal, such as TA hours, this handout, Edstem, and your fellow classmates!
	- Second, this looks like an intimidating project but ***you can do it***! As long as you have the drive to finish this project, it'll get done
	- Lastly, it's important to start early. However, even if you're unable to keep up with the Weenix deadlines, you can still get this project done. It will just require a faster pace
- As always, make sure to read through all of the documentation and resources we provide you. Even if you're strapped for time, this is a marathon -- not a sprint
# Resources
- [VM Handout](https://github.com/brown-cs1690/handout/wiki/VM)
- [VM Help Slides](https://docs.google.com/presentation/d/1lZe7ZiaGS-kZJWsZaRmWu08pJQX9qnszTFUXb6JaPmU/edit#slide=id.p1)
- [Debugging Handout](https://github.com/brown-cs1690/handout/wiki/Debugging)
- [Files and Memory Wiki](https://github.com/brown-cs1690/handout/wiki/Files-and-Memory-Wiki)
# What is Virtual Memory (VM)?
- Virtual Memory is where processes store the stack, heap, read/write data, and read-only code data. Anything stored in a process's virtual address space is stored in Virtual Memory. In Weenix, we manipulate the virtual address space by using a data structure called a Virtual Memory map (`vmmap_t`), and we use data structures called memory objects (`mobj_t`) to represent things stored in this address space such as files and drivers
- In this project, some of the things you will be implementing include (but not limited to): memory objects, shadow objects, the heap, pagefaults, and anonymous objects. Your kernel will be able to start managing user address spaces, run user-level code, and service system calls
- You will not have to implement page tables or the creation of executables. These are handled in `elf.c` and `pagetable.c`. However, it is likely that you will end up GDBing through these files at some point, so we recommend taking a look at these files
# Data Structures
## Memory Objects (`mobj_t`)
- In VFS, memory objects essentially represented vnodes (files, directories, devices), but in VM you will see that they can represent even more
	- A mobj can be one of four types: vnode (`MOBJ_VNODE`), shadow (`MOBJ_SHADOW`), anonymous (`MOBJ_ANON`), or file system (`MOBJ_FS`)
- Remember that a mobj is a collection of pframes (stored in kernel memory) to represent something (such as a file that you're modifying, a process's stack, the file system, etc.)
## Processes (`proc_t`)
- Processes and Virtual Memory are closely intertwined. Processes are each assigned a section of virtual memory where they store their stack, heap, read/write data, and read-only code data
- When working on Procs, you might have noticed that Procs had fields `p_brk`, `p_start_brk`, and `p_vmmap`
	- `p_brk` and `p_start_brk` are how we represent the heap. `p_start_brk` denotes the address where the bottom of the heap is, and `p_brk` denotes the upper bound of the heap
	- `p_vmmap` is the mapping of virtual memory associated with the processes' virtual address space
## Virtual Memory Map (`vmmap_t`)
- A `vmmap_t` is how we represent a process's virtual address space. It is essentially a list of `vmarea_t`s
## Virtual Memory Areas (`vmarea_t`)
- A `vmarea_t` is how we represent chunks of a process's virtual address space. For example, say we wanted to reserve a chunk of an address space for a file. We would use a `vmarea_t` to tell the process that this chunk of the address space is occupied
- A `vmarea_t` has a range from `[vma_start, vma_end)` 
	- A `vmarea_t` could be `[3,5)` -- pages 3 and 4 (doesn't include 5!). The next `vmarea_t` can then be `[5, 7)`
	- Draw this out to get a better sense of what it looks like!
- A `vmarea_t` also has the following fields:
	- `vma_off` - the offset from the beginning of a `mobj_t` that a `vmarea_t` represents. We need this field so that we can `mmap()` sections of a file into processes' address spaces. For example, say pages 20-25 of the file. We need to keep track of this offset, which, in this case, would be 20 pages
	- `vma_prot` - the permissions that a process has with this `vmarea_t`. For example, a process may have read and write access to a file mapped to this area, or only read access because the area represents a process's code segment. See the macros section below for specific permissions
	- `vma_flags` - the type of mapping that this `vmarea_t` represents. See the macros section below for specific flags
	- `vma_vmmap` - the `vmmap_t` that the `vmarea_t` belongs to
	- `vma_obj` - the underlying `mobj_t` of the `vmarea_t` (each `vmarea_t` is "backed" by some type of mobj -- the data it's representing)
	- `vma_plink` - the link that this `vmarea_t` has on its `vmmap_t`'s list
## Threads (`kthread_t`)
- Threads are related to virtual memory in that they store metadata such as the kernel stack and register state (particularly the instruction pointer, stack pointer, and frame pointer), which will be very important when you implement `do_fork()`
# Macros
## `vmarea_t` Macros
- Permissions (`vma_prot`) -- defined in `mman.h`
	- `PROT_NONE` - no access
	- `PROT_READ` - read access
	- `PROT_WRITE` - write access
	- `PROT_EXEC` - execution access
- Mapping flags (`vma_flags`) -- defined in `mman.h`
	- `MAP_SHARED` - `vmarea_t` is shared between multiple processes
	- `MAP_PRIVATE` - `vmarea_t` is not shared with anyone
	- `MAP_ANON` - the underlying `mobj_t` is an anonymous object
	- `MAP_FIXED` - map the file at an address and remove/shrink any existing vmareas that would overlap
- Directions (used in `vmmap.c` and `mmap.c`) -- defined in `vmmap.h`
	- `VMMAP_DIR_HILO` - search through a vmmap from high addresses to low addresses
	- `VMMAP_DIR_LOHI` - search through a vmmap from low addresses to high addresses
## General Macros
- `ADDR_TO_PN(vaddr)` - takes in a virtual address and returns the virtual page number of the page containing it
- `PN_TO_ADDR(pn)` - converts a virtual page number to the virtual address
- `PAGE_OFFSET(addr)` - given the virtual address within a page, returns the page offset (relative to the starting address of the page)
	- Similar to `S5_DATA_OFFSET` from S5FS -- probably helpful for reading/writing
- `PAGE_ALIGN_UP(addr)` - given a virtual address of a page, returns the aligned address (an address like 4096 that's already aligned would not change)
- `PAGE_ALIGN_DOWN(addr)` - given a virtual address of a page, returns the aligned down address
- `PAGE_ALIGNED(addr)` - returns 1 if the virtual address is page aligned
- `USER_MEM_LOW` - userland lowest address
- `USER_MEM_HIGH` - userland highest address

# System Calls
# Access Checks
# Pagefaults
# Fork
# Shadow Objects
# Page Faults 
# Fork

# To-Dos and To-Donts
## What is completed for you?
- Pagetables (and pagetable translation)
	- However, you *will* be using functions that manipulate pagetables. These functions add mappings to the pagetables and flush the TLB (pagetable cache) whenever pagetables are changed
- Virtual memory mapping (the memory mapping for files and processes will be done for you but it will be using your code to do so -- you won't have to manually map out any virtual memory)
- The majority of system calls (though there are some for you to fill in)
- Execution of userland programs (you will be testing the programs in `user/usr`) -- if your code doesn't work though you won't be able to enter userland correctly!
## What do you have to complete?
- Operations on vmmaps/vmareas
	- Use `vmtest.c` and the autograder tests to confirm that this works correctly
- `mobj_t` operations for Anonymous Objects and Shadow Objects
- System calls -- `do_mmap()`, `do_munmap()`, `do_brk()`, `do_fork()`, `sys_read()`, `sys_write()`, `sys_getdents()`
- Access checks (checking if virtual address has certain permissions)
- Handling a pagefault
- Various loose-ends updating and completion (functions in a few different files)
# Files you'll be using during this project
You will be directly modifying the following files:
- `access.c`
	- Functions for checking permissions at a `vaddr` or range of `vaddr`s
- `anon.c`
	- Implement Anonymous Objects
- `brk.c`
	- Implement the brk syscall (`do_brk`), which modifies the heap's ending address
- `fork.c`
	- Implement the fork syscall (`do_fork()`)
- `mmap.c`
	- Implement the mmap syscall, which adds a mapping to a process's address space (vmmap) and munmap syscall (unmaps)
- `pagefault.c`
	- Handle a user pagefault by updating the pagetable with the vmmap
- `shadow.c`
	- Implement Shadow Objects
- `vmmap.c`
	- Functions dealing with vmmap and vmarea manipulation
- `kthread.c`
	- Update `kthread_create()` for VM (if necessary)
	- Implement `kthread_clone()`
- `proc.c`
	- Update `proc_create()` for VM
		- `p_pml4`, `p_vmmap` and `p_vmmap->vmm_proc`
	- Update `proc_cleanup()` for VM
		- Clean-up the `p_vmmap`
- `s5fs.c`
	- Implement `s5fs_mmap()`
- `memdevs.c`
	- Implement `zero_mmap()`
- `vnode_specials.c`
	- Implement `chardev_file_mmap()`, `chardev_file_fill_pframe()`, `chardev_file_flush_pframe()`
It will be helpful to refer to the following files:
- `vmmap.h`
	- Struct definitions for `vmmap_t` and `vmarea_t`
- `syscall.h`
	- Struct definitions for `read_args_t`, `write_args_t` and `getdents_args_t`
- `exec.c`
	- See how userland actually gets entered in code
- `pagetable.c`
	- See how pagetables are implemented
# Testing
There will be several stages of testing throughout this project. You can think of three checkpoints:
- Getting vmmaps/vmareas working correctly
- Trying to enter userland
- Running the userland shell
1. Getting vmmaps/vmareas working correctly
	- A first good goal is to get your vmmap/vmarea code correct
	- Use `vmtest.c` and the provided autograder tests to ensure this
		- You can run the autograder tests locally in your `vmtest.c` file. You'd use it the same way you've done in previous projects with `kmain.c` modifications
	- The autograder tests require that you have implemented the other parts of the project too -- not just your vmmap code, but this is a good place to start testing
2. Trying to enter userland
	- Now that your autograder tests are passing, you're probably trying to enter userland
	- The next step here is to test `segfault` and `hello`
	- In your `initproc_run()` you want to use `kernel_execve` to run `segfault` and `hello`. You can put the code below between the VFS initialization and the kshells being created
	- Finally, to debug this you want to use GDB: `new-userland hello` or `new-userland segfault` depending on which one you're debugging
		- Put a breakpoint on `do_exit()` -- if `segfault` is working correctly then the address causing the pagefault is `0x0` and the previous frame in the backtrace should be `handle_pagefault()`. If `hello` is working correctly then you should see "Hello, World!" being printed on your kshell
```
char *argv[2] = {"hello", NULL}; 
char *envp[1] = {NULL}; 
kernel_execve("/usr/bin/hello", argv, envp);

char *argv[2] = {"segfault", NULL}; 
char *envp[1] = {NULL}; 
kernel_execve("/usr/bin/segfault", argv, envp);
```
3. If you've made it this far that means you've successfully entered userland! That means you're able to use `kernel_execve("/sbin/init", argvec, envvec)` and your user shell is open without any issues
	- There are a series of tests that you can run in your user shell [which are on the VM handout](https://github.com/brown-cs1690/handout/wiki/VM#userland-tests)
	- The commands `parallel` and `repeat` are helpful for testing purposes
	- Try using different shells concurrently
	- Ultimately, you should **be able to pass these tests with `DYNAMIC` enabled**
		- Some S5FS tests will fail if `DYNAMIC` is disabled
	- Come up with creative ways to break your OS
# Debugging
- As always, the [debugging handout](https://github.com/brown-cs1690/handout/wiki/Debugging)is super helpful for debugging techniques. It will be particularly helpful to look at debugging pagefaults and userland
	- `new-userland <test>` will be something you refer to a lot
- Use KASSERTs, GDB, and DBG print statements
# FAQs
# Getting Started (2)
- Order of how to do things (probably good)
	- Before userland (getting pagefault and vmmap stuff working) Plus testing the vmmap
	- sbin init (entering userland)
	- Once you've entered userland