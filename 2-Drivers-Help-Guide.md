# What is Drivers?
- Drivers are pieces of software that allow the operating system to communicate with hardware devices. For example, your computer has audio drivers, which might take high level OS commands and process them into low level hardware commands that your speakers can understand and execute.
- For this project, you will be coding portions of the drivers for a TTY, SATA hard disk drive, and some special memory devices.
# Data Structures
# Devices
# TTY
# Line Discipline
- What it is and how typing a character works
# Constants
# To-Dos and To-Donts
# Files you'll be using during the project
# Testing
# Debugging
# FAQs
- How are special characters handled?
    - Enter on blank line: The kshell prompt should print again
    - Backspace: delete the character and emit (or no-op if there's no character to delete)
    - ETX: remove the uncooked part and have a '\n' written on the terminal
- How do the `chardev_ops` relate to the functions we write?
    - You are technically writing the functions for `chardev_ops`! As an example, for a tty, they correspond to `tty_read` and `tty_write`. To use them, if you have a pointer to `chardev_t`, let's say `cd`, to invoke its operations, you can do `cd->cd_ops->read()`, see `driverstest.c` for an example.
- What do the `null_read` and `null_write` do?
    - `tty_read` and `tty_write` correspond to the `cd_ops` for a tty, `null_read` and `null_write` correspond to the `cd_ops` for the device `/dev/null`. You are responsible for implementing the function `null_write` directly—if you were to invoke the `cd_ops->write()` on the character device corresponding to `/dev/null`, it would eventually invoke the `null_write` function.
- `vterminal_key_pressed` vs `vterminal_write`?
    - `vterminal_key_pressed` will get the raw part of the buffer and display that to the vterminal — you should call this function only for non-special characters. `vterminal_write` is used for displaying the special characters, namely, `\n` and `\b`. While `\n` should be placed in the line discipline buffer, `\b` should not.
# Getting Started
- Double check that Drivers = 1 is set in `Config.mk`
- Read. Read through all of the documentation we give you. It will save you _a lot_ of time if you spend some time reading through things and understanding how Drivers works. You won't get a 100% understanding on your first read, but it's good to have some baseline understanding of what you're implementing
- You can start with any of the files. You may find `memdevs.c` and `sata.c` the easiest files to write code for. `tty.c` also shouldn't be too demanding. `ldisc.c` will be the trickiest as you will writing functions that deal with the line discipline's buffer and user input
- Try messing around with the Linux command line to get a feel for how your kshell will work
