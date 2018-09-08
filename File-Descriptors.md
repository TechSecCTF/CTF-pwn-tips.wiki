File Descriptors are handles that are used to read and write to "files". Of course, since "everything is a file" on linux, file descriptors also allow you to do all sorts of things beyond manipulating files.

The file descriptors are just non-negative integers that map to the relevant file via the process's file descriptor table (maintained by the kernel). This table also keeps track of if you're allowed to read or write from the file. 

# Standard <blah>

There are three standard file descriptors open at the start of any unix process: standard input, standard output, and standard error, with the corresponding integer values of 0, 1, and 2 respectively. 

Reading from standard input allows you to read user input. `scanf` and `gets` are really nothing more than wrappers around `read(0, ...)`. Writing from standard output allows your program to output data. `printf` and `puts` are really wrappers around `write(1, ...)`. Standard error is used for logging errors.

# Open and Close

When you call `open` with a filepath, it returns a new file descriptor which maps to that new file. File descriptors are always assigned sequentially, so if the first thing you do in a program is open a file, you'll get assigned file descriptor 3. 

When you call `close` with a file descriptor, it removes the mapping from the table. Suppose you plan on running a program as a daemon and you want to `printf` to a file instead of standard out. If you first `close(1, ...)` and then `open('out.log'...)`, `out.log` will get assigned the file descriptor 1, so `printf` will output to `out.log`. (As it turns out, this is basically how Unix redirection (`echo hi > out`) works on the command line).

# `dup` and `dup2`

`dup` and `dup2` are system calls that create a copy of a file descriptor. `dup2` is newer and takes two arguments: the old file descriptor and the desired number of the new file descriptor. (If the new file descriptor is open, it's first closed). 


 

