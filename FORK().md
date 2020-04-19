A process has this memory spaces

* Stack
* Heap (malloc)
* Literals
* Instructions

But do not forget that this is virtual memory managed by the kernel, making an ilusion to the process that he has all the space available 

**fork()**
the kernel do:
1. reserves a place for the child in the  process table
1. assign an id to the child process
1. make a copy of the context of the father process in à new process space
1. return the new identifier (process id) to the father

![fork](https://github.com/jazminsofiaf/process_examples/blob/master/Process.gif)
