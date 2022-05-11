PCB( Process Control Block )
proc.h -> struct proc

Process state
new -> ready -> running -> exit 
                        -> wait

new = Fork()

proc.c -> userinit() 
-> allocproc() = to allocate a new PCB
-> setupkvm() = to set up the kernel address space
-> inituvm() = initcode (initcode.S) to user-space
-> p->tf->eip = 0; = set up trapframe to “return” to initcode

proc.c -> allocproc()
1. PCB Table 내에 Free된 영역 찾는다.
2. Kernel Stack에 allocate
3. New Process를 Kernel Stack에 set up
   p->context->eip = (uint)forkret; = the “only” way to create a new process is through fork (the stack is set up for the forked child to return to user space)

