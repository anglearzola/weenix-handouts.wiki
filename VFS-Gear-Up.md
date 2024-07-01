## What is Virtual File System (VFS)?
- VFS is an interface (API) between high-level kernel and various possible filesystems (e.g. ramfs, s5fs, procfs, ext4, zfs, ntfs)
	- You'll be using ramfs as your filesystem for VFS, but you'll be writing a filesystem during S5FS that will replace ramfs
	- The design here allows us to define general functions for filesystems such as `namev_lookup()` and `do_write()` which will utilize a vnode's corresponding function that is defined by the filesystem. For example, `namev_lookup()` will use a vnode's lookup operation. During VFS, that would then call `ramfs_lookup()`
		- In `ramfs.c`, look at the `ramfs_dir_vops` and `ramfs_file_vops`. You're not required to know how these work, but it would be helpful to look through `ramfs.c` because you will be writing similar functionality for S5FS and the ramfs functions are called when you use a vnode's operation ("vnops")
- It partially defines operations like `open()`, `close()`, `read()`, `write()`, `mkdir()`, `mknod()`, etc., which call upon the underlying functions such as `do_open()`, and `do_read()`
	- You will be writing these syscalls in VM, which in the process ultimately calls upon the `do` methods that you write in VFS
- For a visual of where VFS fits into Weenix take a look at slide 3 of the help slides
## Data Structures
### Vnodes (vnode_t)
- Can represent files, directories, links, block devices, and character devices. Depending on what it represents, the vnode operations and the associated routines may vary (`vn_ops`). These operations manipuate the data the vnode represents (reading, writing, etc.)
- Each one is initialized by the filesystem
- One for each directory and file (and link, etc.)
- Contains operations (methods) for this object (function pointers to the underlying filesystem functions)
- Contains attributes such as type of vnode and pointer to inode (filesystem implementation's counterpart to vnode)
### Files (file_t)
- Represents files on the filesystem
- Contains the position in the file you're currently at
- Contains the mode in which the file was opened (read, write, append, max)
- Contains the underlying vnode corresponding to the file
- Files are "open" when they're being pointed to in a process's file descriptor table. If a file descriptor is pointing to NULL then that file descriptor is not being used
	- Multiple processes or different file descriptor entries in the same process can point to the same `file_t` , so it's important to manage your locks correctly!
### File System (fs_t)
- Represents the filesystem itself
- Includes info like the root vnode of the filesystem ("/"), FS ops (like reading vnodes, i.e. initializing a vnode from the underlying filesystem)
- Only one mounted filesystem is required - and the mounting is hard-coded (don't need to worry about it). For more information about mounting, refer to the VFS handout
#### Memory Management and Locking
- **Make sure to lock the vnode if you're using its `vn_ops` or modifying a vnode's field** -- `vlock()`, `vunlock()`,`vlock_in_order()`, and `vunlock_in_order()` will be essential for managing vnode locks
	- These functions actually lock and unlock the underlying memory object for a vnode to protect access to the memory object's page frames when an operation blocks (when interacting with the disk). This will make more sense in later projects!
- We only want vnodes to be around when the file is open or in-use to be efficient with memory
	- Vnodes are reconstructed by the filesystem by reading the corresponding data off the disk (filesystem op `read_vnode()`)
	- To minimize space usage, we can keep a reference count and free the vnode when the ref count drops to zero
	- To manage refcounts for vnodes we use `vref()` (increment refcount) and `vput()` (decrement refcount)
	- Weenix panics on shutdown if the refcount is nonzero
- Be sure to properly manage refcounts in the functions you write. Think about the net gain/loss in refcounts for different functions. It will depend on whether you're *actively* using the vnode after the function's end. This can refer to you using the vnode outside of the function that you initialized it in
- Be sure to look at ramfs routines that affect refcounts such as `ramfs_lookup()` -- you want to `vput()` the vnode if you're no longer using it after `ramfs_lookup()` is called
- You will *not* have to call `vget()` directly to retrieve vnodes during VFS. However, you may end up calling `fget()` directly to retrieve files. The alternative is accessing the process's file descriptor table directly for the file, with the difference being that `fget()` refs the file whereas accessing the file through the file descriptor table directly doesn't
	- Refcounts for vnodes and files are different. A `file_t`'s reference count indicates how many times a `file_t` has been referenced—in other words, the number of file descriptor entries that refer to it. The reference count of its corresponding vnode will increase when the file is created and it will decrease when the file's reference count drops to zero
## Macros and Flags
## To-Dos and To-Donts
## Namev
## Syscalls
## Files you'll be using during the project
## Testing
## Debugging
## FAQs
## Getting Started
