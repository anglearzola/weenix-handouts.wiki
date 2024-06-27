## What is Virtual File System (VFS)?
---
- VFS is an interface (API) between high-level kernel and various possible filesystems (e.g. ramfs, s5fs, procfs, ext4, zfs, ntfs)
	- You'll be using ramfs as your filesystem for VFS, but you'll be writing a filesystem during S5FS that will replace ramfs
- It partially defines operations like `open()`, `close()`, `read()`, `write()`, `mkdir()`, `mknod()`, etc., which call upon the underlying functions such as `do_open()`, and `do_read()`
![[Pasted image 20240627160727.png]]
## Data Structures
---
### Vnodes (vnode_t)
### Files (file_t)
### File System (fs_t)
## Macros and Flags
---
## To-Dos and To-Donts
---
## Namev
---
## Syscalls
---
## Files you'll be using during the project
---
## Testing
---
## Debugging
---
## FAQs
---
## Getting Started
---
