A process has this memory spaces

* Stack
* Heap (malloc)
* Literals
* Instructions

![memory](https://github.com/jazminsofiaf/process_examples/blob/master/pics/HOY4C.png)

But do not forget that this is virtual memory managed by the kernel, making an ilusion to the process that he has all the space available 
![virtual](https://github.com/jazminsofiaf/process_examples/blob/master/pics/virtualaddresses.jpg)

**fork()**
the kernel do:
1. reserves a place for the child in the  process table
1. assign an id to the child process
1. make a copy of the context of the father process in à new process space
1. return the new identifier (process id) to the father

![fork](https://github.com/jazminsofiaf/process_examples/blob/master/pics/Process.gif)

![thread](https://github.com/jazminsofiaf/process_examples/blob/master/pics/Single-Threaded-Process-and-Multi-Threaded-Process.png)


the child heredity 
1. group process
1. nice value (priority)
1. working directory
1. open files table 


`sleep()` : do nothing some time

`getpid() `: return the process id

`getppid() `: return the process id of the parent

`exit()`: ends thread
when the child ends the exit(n) code is returned to the parent. 
* If the process ends their children are adopted by init process. 
* the kernel free all the resources
* the process is in zombie state (the register is in the kernel process table)
* when the status code is readed the process is deleted

to sincronize process:


`wait() `: the parent wait until any child is finish

`waitpid() `: the parent wait until a specific child is finished
	
