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
	- To manage refcounts for vnodes we use `vref()` (increment refcount) and `vput()` (decrement refcount). If a vnode is locked you can use `vput_locked()`
	- Weenix panics on shutdown if the refcount is nonzero
- Be sure to properly manage refcounts in the functions you write. Think about the net gain/loss in refcounts for different functions. It will depend on whether you're *actively* using the vnode after the function's end. This can refer to you using the vnode outside of the function that you initialized it in
- Be sure to look at ramfs routines that affect refcounts such as `ramfs_lookup()` -- you want to `vput()` the vnode if you're no longer using it after `ramfs_lookup()` is called
- You will *not* have to call `vget()` directly to retrieve vnodes during VFS. However, you may end up calling `fget()` directly to retrieve files. The alternative is accessing the process's file descriptor table directly for the file, with the difference being that `fget()` refs the file whereas accessing the file through the file descriptor table directly doesn't
	- Refcounts for vnodes and files are different. A `file_t`'s reference count indicates how many times a `file_t` has been referenced—in other words, the number of file descriptor entries that refer to it. The reference count of its corresponding vnode will increase when the file is created and it will decrease when the file's reference count drops to zero
## Constants, Macros and Flags
### Helpful Macros and Constants
- There are constants that you should use during VFS. These constants are defined in `config.h`
	- `NFILES` - maximum number of open files
	- `NAME_LEN` - maximum length for directory entry name
- There are macros that you should use during VFS. To use these macros, you should pass in a vnode's `vn_mode`. These macros are defined in `stat.h`
	- `S_ISCHR(mode)` - returns 1 if the vnode is a char device
	- `S_ISDIR(mode)` - returns 1 if the vnode is a directory
	- `S_ISBLK(mode)` - returns 1 if the vnode is a block device
	- `S_ISREG(mode)` - returns 1 if the vnode is a regular file
### OFLAGS, File Modes, and Masking
- There will be flags passed into `do_open()` and `namev_open()` referred to as "oflags". These flags are defined in `fcntl.h`
	- `O_CREAT` - create the file if it's non-existent
	- `O_TRUNC` - truncate the file to zero length
	- `O_APPEND` - append to the file
	- `O_RDONLY` - file is read-only
	- `O_WRONLY` - file is write-only
	- `O_RDWR` - file is accessible to reading and writing
-  To take advantage of flags, we use bit masking!
	- For example, to check if a file is open only for writing, you can check if `oflags & O_WRONLY` returns 1
- There are flags that specify the mode in which a file was opened to restrict operations that can be performed on the underlying vnode. These flags are defined in `file.h`
	- `FMODE_READ`, `FMODE_WRITE`, `FMODE_APPEND`, `FMODE_MAX_VALUE` (all three)
- In `do_open()` you will be converting oflags into file modes
	- If you find that a file's access is read-only then the mode will be `FMODE_READ`
	- To combine multiple mode flags, use `|`(`FMODE_READ | FMODE_WRITE` if the file is read and write accessible)
	- If a file is accessible to reading and writing and the `O_APPEND` oflag is set, then you should use `FMODE_MAX_VALUE`
## To-Dos and To-Donts
## Namev
## Syscalls
## Files you'll be using during the project
## Testing
## Debugging
## FAQs
## Getting Started
