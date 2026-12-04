A **kernel** is a computer program at the core of a computer's operating system that always has complete control over everything in the system. The kernel is also responsible for preventing and mitigating conflicts between different processes. It is the portion of the operating system that is always resident in memory and facilitates interactions between hardware and software components.

A full kernel controls all hardware resources (e.g. input/output (I/O), memory and cryptography) via device drivers, arbitrates conflicts between processes concerning such resources, and optimizes the use of common resources, such as the CPU, cache, file systems and network sockets.

On most systems, the kernel is one of the first programs loaded on startup (after the bootloader). It handles the rest of startup as well as memory, peripherals and input/output (I/O) requests from software, translating them into data-processing instructions for the central processing unit (CPU).

The critical code of the kernel is usually loaded into a separate area of memory, which is protected from access by application software or other less critical parts of the operating system. The kernel performs its tasks, such as scheduling processes, managing hardware devices such as the hard disk, and handling interrupts, in this protected kernel space.

In contrast, application programs such as browsers, word processors, or audio and video players use a separate area of memory called user space. This prevents user data and kernel data from interfering with each other and causing instability and slowness. It also prevents malfunctioning applications from affecting other applications or crashing the entire operating system.

Even in systems where the kernel is included in application address spaces, memory protection is used to prevent unauthorized applications from modifying the kernel.

The kernel's interface is a low-level abstraction layer. When a process requests a service from the kernel, it must invoke a system call, usually through a wrapper function.

There are different kernel architecture designs:

- **Monolithic kernels:** Run entirely in a single address space with the CPU executing in supervisor mode, mainly for speed.
    
- **Microkernels:** Run most, but not all, of their services in user space, like user processes do, mainly for resilience and modularity. MINIX 3 is a notable example of microkernel design.
    
- **Modular kernels:** Some kernels, such as the Linux kernel, are both monolithic and modular because they can insert and remove loadable kernel modules at runtime.
    

This central component of a computer system is responsible for executing programs. The kernel takes responsibility for deciding at any time which of the many running programs should be allocated to the processor or processors.

![](https://www.youtube.com/watch?v=5S-tTDeFZfY)

**Related:**
[[Operating Systems]]
[[Hardware]]
[[Software]]