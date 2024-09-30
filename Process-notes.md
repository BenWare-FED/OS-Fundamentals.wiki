**_Process_**: A container for the resources of a program.

**_Handles_**: The resources need for the process. They are stored in the Handle Table.

**_Token_**: Security

**_Virtual Address Space(VAS)_**: The virtual addresses that a program can use.

**_Thread_**: The actual part of the program that is running.

## Process states

_**New**_

_**Ready**_

_**Waiting**_

## **Parts of the process in memory**

In the user space

**_text_**: The actual code

**_data_**: The global variables

**_heap_**: Dynamically allocates memory.

**_stack_**: Contains local variables, return addresses, and function parameters.

## Process control Block(PCB)

Stores information and data about processes. Stored in the kernel mode

_**process state**_: The status of the process such as running or interrupted.

_**process number**_: The numerical ID of the process.

_**program counter**_:Keeps track of what statement is going to be executed next

_**registers**_: Stores data contained in the registers if another process needs to use the registers.

_**memory limits**_

_**list of open files**_

## Types of processes

_**User Processes**_:

_**Service Processes**_:

_**System Processes**_:

_**Environment subsystem server processes**_: Service from the kernel mode to the user mode.

## IPC & Synchronization

_**IPC**_: Interprocess communication. Two methods are message passing and shared memory.

_**Message Passing**_:

_**Shared Memory Passing**_:

_**Pipes**_: This thing |. Only goes in one direction.

_**Sockets**_: Low level communication technique. Is the IP address + the port. ex 146.86.5.20:1625  going to 161.25.19.8:80

## Windows stuff

System calls to create processes

 CreateProcess

 CreateProcessAsUser

## Linux stuff

Need to use fork() and exec() to create a new child process

fork():

exec(): Replaces the code in the child process with that of a different program.