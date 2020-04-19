# Syscall 
**fork()**
the kernel do:
1. reserves a place for the child in the  process table
1. assign an id to the child process
1. make a copy of the context of the father process
1. return the new identifier (process id) to the father