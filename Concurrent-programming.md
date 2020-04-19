# Some definitions
## Program
data set, assignments and flow control instructions that compile to machine instructions, which are executed sequentially in a processor and access data stored in main memory or secondary memories.
## Concurrent Program
 A set of sequential programs that can be run in parallel.	
## Process
finite set of atomic instructions: each of the sequential programs that conforms the concurrent program.	
## Control pointer
own pointer of each process that point to the next instruction to execute.
Concurrent execution
Task A, and task B need to happen independently of each other. À starts running and then  B starts running before A is finished. execution of a sequence of atomic instructions obtained of arbitrary insert the atomic instructions of the process that compose the program.
## Parallel execution
There are differents ways to accomplish concurrency, one of them is parallelism: having multiples CPUs running differents tasks at the same time.  (other way is context switching) 
## Multi-programing
is the concurrent execution of several independent programs on one processor.
## Parallel system
System compound with many programs that execute simultaneously in different process. 
		 	 	 		
						
## Multitasking:
execution of multiple process concurrently in certain period of time. The scheduler (part of the kernel of the operation system) is in charge of coordinate the access to the processor				
## Multithreading
construction provided by some programming languages that allows to execute on concurrently in differents threads inside the same program.
There is a tremendous gap between the mechanical processing and the speed of electronic devices. The operating system allows I/O operations to proceed in parallel with the computation. It is easy create an operating system that overlap I/O and computation but it is difficult to write an application that take advantages of this. 

Then arise the need to synchronize the execution of the process and communicate data among them. 
Time slicing = share the processor among several computations. Rather than wait for computation block for à pending competition  of an I/O operation (hardware), time is used for another computation, and interrupt to check at predetermined intervals. The scheduler can take into account priority considerations. Interactive time sharing  system use time slice to give a group of user the illusion that each one has access to a different computer. And is useful also in à personal computer where each process will be concurrently active in different windows. 
The key of successful multiprogramming is that ensure that different process use different resources, the processor, the disk, the display. 

We can save a problem by decomposition into several concurrent problems. The smaller the task the more potential concurrency but the higher the overhead. 
An example of perform improvements is the merge sort algorithm, given an array the two sort algorithm of each half can be run in parallel. And the merge when the two finished. 	


# Syscall 
**fork()**
the kernel do:
1. reserves a place for the child in the  process table
1. assign an id to the child process
1. make a copy of the context of the father process
1. return the new identifier (process id) to the father

