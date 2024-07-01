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
### Files (file_t)
### File System (fs_t)
## Macros and Flags
## To-Dos and To-Donts
## Namev
## Syscalls
## Files you'll be using during the project
## Testing
## Debugging
## FAQs
## Getting Started
