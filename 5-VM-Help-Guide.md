# What is Virtual Memory (VM)?
- Virtual Memory is where processes store the stack, heap, read/write data, and read-only code data. Anything stored in a process's virtual
address space is stored in Virtual Memory. In Weenix, we manipulate the virtual address space by using a data structure called a Virtual Memory map (vmmap_t), and we use data structures called memory objects (mobj_t) to represent things stored in this address space such as files and drivers. We'll cover each of these more in the Data Structures section of this handout.
- In this project, you will be implementing a good chunk of Virtual Memory. This includes, but is not limited to, memory objects, shadow objects, the heap, pagefaults, and anonymous objects. 
- You will not have to implement page tables or the creation of executables. These are handled in elf.c and pagetable.c. However, it is likely that you will end up GDBing through these files at some point, so we recommend taking a look at these files.

# Data Structures
## Processes (proc_t)
- Remember Procs? Well, as mentioned in that handout, Processes and Virtual Memory are closely intertwined. Processes are each assigned a section of virtual memory where they store the stack, the heap, read/write data, and read-only code data. 
- When working on Procs, you might have noticed that Procs had fields p_brk, p_start_brk, and p_vmmap.
	- p_brk and p_start_brk are how we represent the heap. p_start_brk denotes the address where the bottom of the heap is, and p_brk denotes the upper bound of the heap. We'll cover these two fields later.
	- p_vmmap is the mapping of virtual memory associated with the processes' virtual address space. We'll cover this data structure in more depth right now.
## Virtual Memory Map (vmmap_t) and Virtual Memory Areas (vmarea_t)
- A vmmap_t is how we represent a process's virtual address space. It is essentially a list of vmarea_ts.
- A vmarea_t is how we represent chunks of a process's virtual address space. For example, say we wanted to reserve a chunk of an address space for a file. We would use a vmarea_t to tell the process that this chunk of the address space is occupied.
- A vmarea_t has the following fields:
	- vma_start: This field is the page at which a vmarea_t starts.
	- p_vmmap is the mapping of virtual memory associated with the processes' virtual address space. We'll cover this data structure in 
        - p_vmmap is the mapping of virtual memory associated with the processes' virtual address space. We'll cover this data structure in 

# Arbitrary Functions from Other Projects You Will Change

