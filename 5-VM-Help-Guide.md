### Theme Song: Fork - 2 Chainz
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
## `read()`
## `write()`
## `getdents()`
# Access Checks
## `addr_perm()`
## `range_perm()`
# Pagefaults

# Shadow Objects

# Important Functions
## `handle_pagefault()`
- `handle_pagefault` is a function call that, well, handles pagefaults. More specifically, a `handle_pagefault` is the protocol that occurs when a program tries to access an area of memory that is not currently located on the system RAM. It might be easier to think of `handle_pagefault` as a function that takes in a virtual address and associates it with a physical one.
- `handle_pagefault` takes in an address as well as flags indicating the cause of the pagefault (see pagefault.h for explicit values).
- So when `handle_pagefault` gets an address, it first checks to see if the address corresponds to a valid page. If it doesn't, then it segfaults.
- `handle_pagefault` then checks to see if the page can be accessed in the manner specified by the flags.
- After it's confirmed that the address corresponds to a valid page and has valid permissions, `handle_pagefault` then attempts to get a valid pageframe (`pframe_t`) corresponding to the address. Note that the address of this page is a physical address.
- 
## `do_fork()`
- `do_fork` is a function call that duplicates the current process. We'll call the new process the _child_ process and the old process the _parent_ process.
- At a high level, `do_fork` might not seem that difficult, but there are lots of intricacies that happen when we clone a process. One of the key difficulties of `do_fork` lies in what happens to all of the `vmarea_t`s of our parent process. Should we copy them or use the ones that are associated with the parent process? Take a look at `kthread_clone` and `vmmap_clone`. 
- What do we need to do in order to duplicate a process? Well, we need to create the child process, duplicate the kthreads from the parent process, and set up the stack, registers, and heap of the child process. Let's break it down section by section:
  - Creating the child process is relatively painless: what function creates a new process? Make sure to error check accordingly.
  - Duplicating kthreads requires that you dive into the `kthread.c` file and fill out kthread_clone. 
  - We need to set up three registers: rax (return value), rip (instruction pointer), and rsp (stack pointer). 
  - For rax, just set it to 0.
  - For rip, remember that the instruction pointer points to the address of the current instruction we wish to execute. Check out the userland_entry function in `exec.c`
  - For rsp, take a look at `fork_setup_stack` in `fork.c`. 
  - The heap is defined by a processes `p_brk` and `p_start_brk`, and should be set up to be identical to the parent process.
- Make sure to unmap the pagetable of the child process and flush its TLB. 
- Finally, make the child process and corresponding thread runnable using `sched_make_runnable`, and return the pid of the child process.
- Remember to error check all functions that can fail, and to cleanup in the case of failure.
# Functions from Other Projects You'll Need to Look At
Make sure to implement/update these while you're working on VM!
- `zero_mmap()` (`memdevs.c`)
- `s5fs_mmap()` (`s5fs.c`)
- `proc_create()` (`proc.c`)
- `proc_cleanup()` (`proc.c`)
- `kthread_create()` (`kthread.c`)
- `kthread_clone()` (`kthread.c`)
# To-Dos and To-Donts

# Files you'll be using during this project
## What is completed for you?
- Page tables (and page table translation)
# Testing
# Debugging
# FAQs
# Getting Started (2)
- Order of how to do things (probably good)
  - Fill out and test `vmmap.c`. Make all mappings shared for now. 
  - Implement the pagefault handler in `pagefault.c`
  - Implement anonymous objects in `anon.c`
  - Fill out the system calls in `syscall.c`
  - Implement memory checks in `access.c` 
  - At this point, try running segfault. If that works, run hello. We do not recommend moving on if hello does not work.
  - Fill out `brk.c` and `mmap.c`
  - Implement `fork.c` and shadow objects in `shadow.c`. Change the mapping permissions to private where applicable.
  - Fill out the functions from other projects that VM relies on.
  - Run through the userland tests. Once you are confident in your implementation of Weenix, set DYNAMIC = 1 in your Makefile.
  - Repeat the steps until dynamic linking works.
  - Congratulations! You've finished Weenix!
  