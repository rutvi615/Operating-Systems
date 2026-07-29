# Operating-Systems
# ARM xv6 Kernel Enhancements

This repository contains four kernel-level enhancements implemented on the ARM port of the MIT xv6 operating system as part of an Operating Systems project. The work focuses on process scheduling, virtual memory, system calls, and kernel testing.

## Assignments

### 1. ARM xv6 Port
- Built and executed the ARM version of xv6 using QEMU.
- Explored ARM-specific boot sequence, memory management, trap handling, and device drivers.
- Verified kernel boot, shell execution, and file system operations.

---

### 2. Boosted Lottery Scheduler
- Implemented a lottery-based CPU scheduler with configurable process tickets.
- Added sleep-aware priority boosting for interactive processes.
- Introduced new system calls:
  - `settickets()`
  - `getpinfo()`
  - `srand()`
- Developed utilities to monitor scheduler behaviour.

---

### 3. On-Demand Paging
- Implemented lazy page allocation using page faults.
- Added support for heap expansion through `sbrk()`.
- Validated read/write page faults.
- Verified parent-child memory isolation after `fork()`.

---

### 4. Kernel Testing
- Developed automated tests for scheduler correctness.
- Evaluated fairness under different ticket distributions.
- Tested virtual memory behaviour.
- Verified kernel stability using QEMU.

## Technologies

- C
- ARM Architecture
- xv6 Operating System
- Process Scheduling
- Virtual Memory
- System Calls
- QEMU

## Learning Outcomes

- Operating System Internals
- Kernel Programming
- Process Scheduling
- Virtual Memory Management
- ARM Architecture
- System Call Design
- Kernel Debugging
