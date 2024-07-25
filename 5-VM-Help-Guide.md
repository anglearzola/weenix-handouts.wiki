# Resources
- [VM Handout](https://github.com/brown-cs1690/handout/wiki/VM)
- [VM Help Slides](https://docs.google.com/presentation/d/1lZe7ZiaGS-kZJWsZaRmWu08pJQX9qnszTFUXb6JaPmU/edit#slide=id.p1)
- [Debugging Handout](https://github.com/brown-cs1690/handout/wiki/Debugging)
- [Files and Memory Wiki](https://github.com/brown-cs1690/handout/wiki/Files-and-Memory-Wiki)
# What is Virtual Memory (VM)?
- Virtual Memory is where processes store the stack, heap, read/write data, and read-only code data. Anything stored in a process's virtual address space is stored in Virtual Memory. In Weenix, we manipulate the virtual address space by using a data structure called a Virtual Memory map (`vmmap_t`), and we use data structures called memory objects (`mobj_t`) to represent things stored in this address space such as files and drivers
- In this project, you will be implementing a good chunk of Virtual Memory. This includes, but is not limited to, memory objects, shadow objects, the heap, pagefaults, and anonymous objects. Your kernel will be able to start managing user address spaces, run user-level code, and service system calls
- You will not have to implement page tables or the creation of executables. These are handled in `elf.c` and `pagetable.c`. However, it is likely that you will end up GDBing through these files at some point, so we recommend taking a look at these files
# Data Structures
## Memory Objects (`mobj_t`)
- In VFS, memory objects essentially represented vnodes (files, directories, devices), but in VM you will see that they can represent even more
	- A mobj can be one of four types: vnode (`MOBJ_VNODE`), shadow (`MOBJ_SHADOW`), anonymous (`MOBJ_ANON`), or file system (`MOBJ_FS`)
- Remember that a mobj is a collection of pframes (stored in kernel memory) to represent something (such as a file that you're modifying, a process's stack, the file system, etc.)
- 
## Processes (`proc_t`)
- Remember Procs? Well, as mentioned in that handout, Processes and Virtual Memory are closely intertwined. Processes are each assigned a section of virtual memory where they store the stack, the heap, read/write data, and read-only code data
- When working on Procs, you might have noticed that Procs had fields `p_brk`, `p_start_brk`, and `p_vmmap`.
	- `p_brk` and `p_start_brk` are how we represent the heap. `p_start_brk` denotes the address where the bottom of the heap is, and `p_brk` denotes the upper bound of the heap. We'll cover these two fields later.
	- `p_vmmap` is the mapping of virtual memory associated with the processes' virtual address space. We'll cover this data structure in more depth right now.
## Virtual Memory Map (`vmmap_t`) and Virtual Memory Areas (`vmarea_t`)
- A `vmmap_t` is how we represent a process's virtual address space. It is essentially a list of `vmarea_t`s.
- A `vmarea_t` is how we represent chunks of a process's virtual address space. For example, say we wanted to reserve a chunk of an address space for a file. We would use a `vmarea_t` to tell the process that this chunk of the address space is occupied.
- A `vmarea_t` has the following fields:
	- `vma_start`: This field is the page number at which a `vmarea_t` starts, _inclusive_.
	- `vma_end`: This field is the page number at which a `vmarea_t` ends, _exclusive_.
	- `vma_off`: This field is the offset from the beginning of a `mobj_t` that a `vmarea_t` represents. We need this field because we don't want to `mmap()` whole files into processes' address spaces. Instead, we sometimes want to `mmap()` in sections of a file, say pages 20-25. We need to keep track of this offset, which, in this case, would be 20 pages.
	- `vma_prot`: This field represents the permissions that a process has with this `vmarea_t`: no access (`PROT_NONE`), read access (`PROT_READ`), write access (`PROT_WRITE`), and execution access (`PROT_EXEC`). See `mman.h` for more details.
	- `vma_flags`: This field represents the type of mapping that this `vmarea_t` represents. If this `vmarea_t` is shared between multiple processes, then it would be marked as shared (`MAP_SHARED`). In contrast, if the `vmarea_t` is not shared with anyone, it would be marked as private (`MAP_PRIVATE`). Some other flags include `MAP_ANON` and `MAP_FIXED`, which indicate that the underlying `mobj_t` is an anonymous object and that the `vmarea_t` represents a fixed address, respectively. We'll cover what a fixed address is later in the handout!
	- `vma_vmmap`: This field represents the `vmmap_t` that the current `vmarea_t` belongs to.
	- `vma_obj`: This field represents the underlying `mobj_t` of the current `vmarea_t`. Recall that `vmarea_t`s are usually associated with objects in memory such as files and drivers.
	- `vma_plink`: This field is just the link that this `vmarea_t` has on its `vmmap_t`.
## Threads (`kthread_t`)
- Threads are related to virtual memory in that they store metadata such as the kernel stack and register state (particularly the instruction pointer, stack pointer, and frame pointer), which will be very important when you implement `do_fork()`. 
# Macros
# Important Functions
## handle_pagefault
## fork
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
# Testing
# Debugging
# FAQs
# Getting Started