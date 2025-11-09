# Notes : Operating System (OS) 
## Unit 1: Introduction to Operating Systems

### High-Level Overview

An operating system (OS) is system software that manages computer hardware, software resources, and provides common services for computer programs. It acts as an interface between the user and the hardware, ensuring efficient and fair use of system resources like the CPU, memory, and I/O devices.

### Why This Unit Matters

Understanding OS basics builds the conceptual foundation for studying later topics such as process management, memory management, file systems, and security. In practice, OS concepts power every device you use—from smartphones and ATMs to servers and supercomputers.

***

## Detailed Section-Wise Notes

### 1. Definition and Purpose of Operating System

An Operating System (OS) is a software layer that:

- Controls and coordinates hardware components.
- Provides an environment for running applications.
- Acts as a resource manager and user interface.

**Key Roles:**

- Resource allocation (CPU, memory, I/O devices)
- Scheduling and multitasking
- File and device management
- Protection and security

**Example:**
When you open multiple browser tabs, the OS decides which one gets CPU time and when. It ensures stability and responsiveness.

### 2. Basic Functions of Operating System

| Function | Description | Example |
| :-- | :-- | :-- |
| Process Management | Creation, scheduling, and termination of processes | Browser processes, background services |
| Memory Management | Allocating and deallocating memory to processes | Paging and virtual memory |
| File Management | Handling file operations and directory structures | File read/write using `cat`, `ls` |
| I/O Management | Communicating with input/output devices | Keyboard, printer, disk, etc. |
| Security and Protection | Controlling access and preventing interference | Login, permissions |
| User Interface | Command-line (CLI) or Graphical (GUI) | Bash shell, Windows desktop |


***

## Real-World Analogy Explanation

Think of the OS as an **airport management system**:

- Pilots (programs) request runway time (CPU time).
- The control tower (OS) allocates runways (resources) fairly.
- The airport terminal (memory) holds passengers (data).
- Security gate (protection) ensures no one enters unauthorized zones.
- Ground staff (device drivers) manage luggage and fueling (I/O).

This analogy helps visualize how the OS coordinates everything efficiently and safely.

***

## OS Internal Technical Explanation

- The OS sits between **hardware** and **application programs**.
- It converts user-level requests into hardware-level instructions through **system calls**.
- It maintains **tables** and **data structures** for processes, memory blocks, and files.

**Example Flow:**

1. User runs `cat file.txt`
2. Shell triggers the **exec()** system call.
3. OS loads the binary into memory.
4. File system module reads `file.txt` blocks into RAM.
5. Data displayed on terminal via I/O subsystem.

***

## Code Examples

### C Code: Using System Calls

```c
#include <stdio.h>
#include <unistd.h>

int main() {
    printf("Current process ID: %d\n", getpid());
    fork(); // Create a child process
    printf("Hello from process %d\n", getpid());
    return 0;
}
```

**Explanation:**
`fork()` creates a new child process. Both parent and child continue execution from the next line.

### Shell Commands Demonstrating OS Behavior

```bash
# Display running processes
ps

# Show CPU/memory usage
top

# Print Working Directory
pwd

# View environmental variables
env

# Check system memory
free -m
```

Each of these commands interact with the kernel through system calls such as `getpid()`, `getenv()`, and `read()`.

***

## Types of Operating Systems

### 1. Batch Operating System

- Jobs are grouped (batched) and executed sequentially.
- No user interaction while executing.
- Common in early mainframes.

**Example:** Payroll or billing systems run at night.

### 2. Multiprogramming System

- Multiple programs reside in memory simultaneously.
- CPU executes one process while others wait for I/O.
- Increases CPU utilization and throughput.

**Analogy:** Like several cooks in a kitchen using time efficiently while others wait for ingredients.

### 3. Time-Sharing System

- Extension of multiprogramming.
- Each user gets a small CPU time slice (quantum).
- Enables interactive computing.

**Command Example:**

```bash
sleep 3 &
sleep 5 &
jobs
```

Multiple jobs execute concurrently; CPU shares time fairly.

### 4. Operating Systems for Personal Computers

- Provide user-friendly GUI and multitasking.
- Examples: Windows, macOS, Linux distributions.


### 5. Operating Systems for Workstations

- Support high-performance computing and networking.
- Examples: UNIX, Solaris.


### 6. Process Control and Real-Time Systems

- Used in industrial control, embedded systems.
- Must respond within strict timing constraints.
- Two types:
    - **Hard Real-Time:** Deadlines must be met (e.g., pacemaker).
    - **Soft Real-Time:** Occasional delays acceptable (e.g., multimedia streaming).

**Code Example (pseudo):**

```
if (sensor_value > limit)
   trigger_alarm();
else
   continue_monitoring();
```


***

## Tables and Charts

### Comparison: Preemptive vs Non-Preemptive OS

| Feature | Preemptive | Non-Preemptive |
| :-- | :-- | :-- |
| CPU Control | OS can take CPU forcibly | Once given, process keeps CPU until done |
| Responsiveness | High | Low |
| Example | Linux, Windows | Early UNIX |

### Comparison: Batch vs Time-Sharing

| Feature | Batch | Time-Sharing |
| :-- | :-- | :-- |
| User Interaction | None | Continuous |
| Turnaround Time | High | Low |
| Response Time | Slow | Fast |
| Example | Payroll System | Interactive login shell |


***

## Algorithms with Solved Example: CPU Scheduling Basics

Although detailed scheduling is covered later, here’s a small Gantt chart example.

### Example: FCFS (First Come First Serve)

Processes: P1=4ms, P2=3ms, P3=1ms
Order: P1 → P2 → P3
Gantt Chart:


| Time | 0 | 4 | 7 | 8 |
| :-- | :-- | :-- | :-- | :-- |
| Process | P1 | P2 | P3 |  |

**Average Waiting Time:** (0 + 4 + 7)/3 = 3.67 ms

***

## Exam-Style Questions

### Short Questions

1. Define an operating system.
2. List five main functions of an OS.
3. Differentiate between batch and time-sharing OS.
4. What is multiprogramming?
5. Give two examples of real-time systems.

### Long Questions (8–10 Marks)

1. Explain in detail the functions of an operating system with suitable examples.
2. Describe the various types of operating systems with real-world applications.
3. Discuss resource management in an operating system.
4. Explain the concept of multiprogramming and its advantages over batch processing.

***

## Viva Questions

1. What is a system call? Give examples.
2. How does an OS differ from application software?
3. Define context switching.
4. Why is time-sharing important?
5. What are real-time constraints?

***

## MCQs

1. Which of the following is NOT a function of the OS?
a) File management
b) Networking
c) Compiling programs
d) Memory management
**Answer:** c) Compiling programs
2. Multiprogramming improves:
a) CPU utilization
b) Memory consumption
c) Disk fragmentation
d) None
**Answer:** a) CPU utilization
3. Time-sharing is mainly designed for:
a) Batch jobs
b) Interactive users
c) Process control
**Answer:** b) Interactive users
4. Real-time systems are mainly used in:
a) Data entry systems
b) Process control systems
**Answer:** b) Process control systems

***

## Summary Notes (Revision-Ready)

- **OS Definition:** Interface between user and hardware.
- **Main Functions:** Process, memory, file, I/O, and device management.
- **System Calls:** Gateways between user programs and kernel.
- **Batch System:** Non-interactive, sequential execution.
- **Multiprogramming:** Multiple jobs share CPU to improve throughput.
- **Time-Sharing:** Many users share CPU for quick response.
- **PC OS:** User-friendly, multitasking.
- **Real-Time OS:** Strict timing constraints for control systems.
- **Commands to Remember:** `ps`, `top`, `free -m`, `env`, `who`, `id`
- **Key Concept:** OS ensures efficiency, fairness, and protection in resource usage.

Diagram (text form):

```
+------------------------------+
|     User Programs            |
+------------------------------+
|     System Calls (API)       |
+------------------------------+
|     Operating System Kernel  |
|  - Process Manager           |
|  - Memory Manager            |
|  - File System               |
|  - Device Drivers            |
+------------------------------+
|     Hardware (CPU, I/O, RAM) |
+------------------------------+
```

# Unit 2: Operating System Organization



## High-Level Overview

Operating System Organization describes how the OS is internally structured, how it interacts with hardware and software, how its core part (the kernel) is designed, and how various services like process, memory, and I/O management are delivered. This unit is essential because a well-designed OS structure ensures modularity, maintainability, efficiency, and security in real-world computing systems.[^3_1][^3_2][^3_3]

***

## Why This Unit Matters in OS

- Defines how the OS manages resources and system calls.
- Shapes performance (speed, modularity, extensibility, maintainability).
- Impacts system reliability, security, and user experience.
- Key to understanding differences in OS families (Windows, Linux, UNIX, macOS, RTOS, etc.).[^3_4][^3_5][^3_1]

***

## Detailed Section-Wise Notes

### OS Structure: From Basics to Advanced

#### Fundamental OS Components

| Layer | Function |
| :-- | :-- |
| Hardware | Physical devices (CPU, RAM, I/O) |
| Kernel | Core of the OS, manages hardware and resources |
| System Call Interface | User applications communicate with kernel |
| Shell or GUI | Human interface (CLI, GUI) |
| User Applications | Programs, compilers, games, editors |

#### Internal OS Organization Models

1. **Monolithic Kernel**
    - All OS services (memory, process, file, device drivers) run in kernel space as a single large program.
    - Pros: Fast execution, direct service calls, high performance.
    - Cons: Difficult to maintain and debug, one bug can crash the system (low isolation).
    - Examples: Linux, UNIX, MS-DOS.[^3_6][^3_5][^3_7][^3_8]
2. **Microkernel**
    - Only essential services (inter-process communication, scheduling, basic memory mgmt) run in the kernel.
    - Non-essential services (filesystems, device drivers) run in user space.
    - Pros: High modularity, increased security, better fault isolation.
    - Cons: More context switches, potential performance overhead.
    - Examples: Minix, QNX, HURD.[^3_2][^3_9][^3_7][^3_8][^3_1]
3. **Hybrid Kernel**
    - Combination: Some key services in kernel, others as modules/services.
    - Examples: Windows NT, macOS XNU, modern Linux (with loadable modules).[^3_7][^3_2]
4. **Layered Structure**
    - OS divided into layers; each layer only interacts with adjacent ones.
    - Pros: Simplicity, easier testing and debugging.
    - Cons: Overhead due to strict layering.
    - Example: THE operating system.
5. **Modular Structure**
    - OS with dynamically loadable modules (device drivers, filesystems).
    - Unix/Linux: Modules loaded via `insmod`, `modprobe`.
6. **Virtual Machine OS Structure**
    - Creates separate virtual instances on the same hardware (e.g., VMware, VirtualBox).
    - Each VM runs its own OS kernel for complete isolation.
7. **Exokernel**
    - Minimal abstraction, direct hardware access for applications.
    - Research/experimental systems.[^3_3][^3_2][^3_7]

***

### Real-World Analogy Explanation

- **Factory Analogy:**
    - The kernel is the factory manager who coordinates all departmental heads (services: memory, process, I/O).
    - A monolithic kernel is like a manager who oversees everything under one roof.
    - A microkernel is like a manager who delegates work to independent supervisors in their own offices (user space), improving error isolation but adding communication steps.

***

### OS Internal Technical Explanation

- OS relies on carefully designed interfaces for system calls (API) — providing a controlled, secure bridge between user programs and kernel resources.
- The kernel is always resident in memory; user applications come and go.
- Device drivers may be compiled into the kernel (monolithic), loaded as modules (modular/hybrid), or stay in user space (microkernel).

**Example Control Flow:**

1. User runs `ls` in terminal -> Shell invokes `exec()` system call.
2. System call interface processes it, passes to kernel.
3. Kernel schedules and loads the program, allocates memory, interacts with filesystem and I/O.

***

### Code Examples (C, Shell, Pseudo-Code)

#### View Kernel and Modules

```bash
# Check running kernel and loaded modules
uname -r
lsmod
```


#### System Call Example: Get System Uptime

```c
#include <stdio.h>
#include <sys/sysinfo.h>
int main() {
    struct sysinfo s_info;
    sysinfo(&s_info);
    printf("Uptime: %ld seconds\n", s_info.uptime);
    return 0;
}
```


#### Microkernel-style Modular Service Example (Pseudo-code)

```
If (needs_file_access) {
    send_message_to_filesystem_service();
    receive_answer_from_filesystem();
}
```


***

### Command-Line Demos

```bash
# Find system architecture
uname -a

# Show OS release info
cat /etc/os-release

# List running kernel modules
lsmod

# Load/unload a kernel module (as root)
insmod mymodule.ko
rmmod mymodule
```


***

### Tables and Comparison Charts

#### Comparison: Monolithic vs Microkernel

| Feature | Monolithic Kernel | Microkernel |
| :-- | :-- | :-- |
| Design Complexity | Single large kernel | Minimal kernel + user services |
| Performance | Faster (fewer context switches) | Slower (more IPC, switching) |
| Modularity | Low | High |
| Security/Isolation | Lower (all in kernel space) | Higher (services isolated) |
| Extensibility | Harder to extend | Easier to extend |
| Examples | Linux, UNIX | Minix, QNX, HURD |


***

#### Types of Kernels Summary Table

| Type | Key Features | Examples |
| :-- | :-- | :-- |
| Monolithic | All services in kernel | Linux, UNIX |
| Microkernel | Only essentials in kernel | Minix, QNX, HURD |
| Hybrid | Mixed approach | Windows NT, macOS XNU |
| Exokernel | Minimal, gives direct access | MIT Exokernel |
| Nanokernel | Extremely lightweight, minimal | Nemesis, XOK (research) |


***

### Algorithm Walkthroughs \& Diagrams

#### Layered OS Structure (Textual Diagram)

```
+---------------------------+
| User Applications         |
+---------------------------+
| Shell/GUI                 |
+---------------------------+
| System Call Interface/API |
+---------------------------+
| Kernel                    |
| - Process Manager         |
| - Memory Manager          |
| - File System             |
| - Device Drivers          |
+---------------------------+
| Hardware                  |
+---------------------------+
```


#### Kernel Operation Walkthrough

1. **Boot:**
BIOS/firmware loads bootloader → bootloader loads kernel into RAM.
2. **Initialization:**
Kernel configures hardware, sets up tables, starts essential services.
3. **User interaction:**
Shell/GUI waits for user commands, relays them to kernel via system calls.
4. **Service Dispatch:**
Kernel executes the requested service (e.g., process creation, file access).

***

### Exam-Style Questions

#### Short

1. Draw and label the layered structure of an OS.
2. Compare Monolithic and Microkernel architectures.
3. Define system calls with examples.
4. What is the role of the kernel?
5. What are loadable kernel modules?

#### Long

1. Explain the structure of modern operating systems with neat diagrams and suitable examples for each type.
2. Describe the main types of kernel architectures and critically compare them.
3. Discuss the advantages and disadvantages of microkernel organization.
4. How does modular organization improve extensibility and maintenance in OS?

***

### Viva Questions

1. What is a kernel? Name types of kernels.
2. How does a monolithic kernel differ from a microkernel?
3. What is the function of system call interface?
4. Why is modularity important in OS design?
5. What is the role of device drivers?

***

### MCQs

1. Which layer of the OS interacts directly with hardware?
a) Shell
b) Kernel
c) Application
d) System call interface
**Ans:** b) Kernel
2. Microkernel approach improves:
a) Performance
b) Fault isolation
c) Speed
d) Complexity
**Ans:** b) Fault isolation
3. Which of these is an example of a hybrid kernel?
a) UNIX
b) Minix
c) Windows NT
d) QNX
**Ans:** c) Windows NT
4. In modular OS, device drivers are:
a) Compiled in kernel
b) User processes only
c) Loadable modules
d) Not required
**Ans:** c) Loadable modules

***

### Summary Notes (Mind-Map/Revision)

- **OS Organization:** How OS is structured (monolithic, microkernel, hybrid, layered, modular, vm, exokernel).
- **Kernel:** The core; manages hardware, resources, critical services.
- **System Calls:** API for communication between user applications and kernel.
- **Modularity:** Important for maintainability, extensibility.
- **Monolithic Kernel:** All-in-one (fast, complex, less secure).
- **Microkernel:** Minimal, modular (slower, more secure, robust).
- **Hybrid:** Balanced approach (e.g., Windows NT, macOS).
- **Commands:** `uname`, `lsmod`, `insmod`, `cat /etc/os-release`
- **Key Exam Points:** Draw and label OS structure, compare kernel types, real-world analogies.

***



[^3_1]: https://drbtaneja.com/structure-of-operating-system-role-of-kernel-and-shell/

[^3_2]: https://herovired.com/learning-hub/topics/kernel-in-operating-system/

[^3_3]: https://www.geeksforgeeks.org/operating-systems/different-approaches-or-structures-of-operating-systems/

[^3_4]: https://www.baeldung.com/cs/kernel-monolithic-vs-microkernel

[^3_5]: https://www.scribd.com/presentation/323442027/Kernel

[^3_6]: https://www.geeksforgeeks.org/operating-systems/monolithic-kernel-and-key-differences-from-microkernel/

[^3_7]: https://www.geeksforgeeks.org/operating-systems/kernel-in-operating-system/

[^3_8]: https://en.wikipedia.org/wiki/Kernel_(operating_system)

[^3_9]: https://www.scribd.com/document/152442741/Monolithic-vs-Microkernel

[^3_10]: https://sriindu.ac.in/wp-content/uploads/2023/10/R20CSE2202-OPERATING-SYSTEMS.pdf

[^3_11]: https://mrcet.com/downloads/digital_notes/CSE/II%20Year/OPERATING%20SYSTEMS%20%20NOTES%20R18.pdf

[^3_12]: https://www.geeksforgeeks.org/operating-systems/last-minute-notes-operating-systems/

[^3_13]: https://www.scribd.com/document/894065638/OS-IT-SHORT-NOTES-1

[^3_14]: https://www.gatevidyalay.com/operating-system/

[^3_15]: https://vardhaman.org/wp-content/uploads/2022/06/OS-Material.pdf

[^3_16]: https://kp.kiit.ac.in/pdf_files/06/Study-Material_CSE_4th_Operating-System_A.-K.-Panda.pdf

[^3_17]: https://www.uomus.edu.iq/img/lectures21/MUCLecture_2021_10241280.pdf

[^3_18]: https://educlash.com/wp-content/uploads/2018/12/Difference-Between-Microkernel-and-Monolithic-Kernel.pdf

[^3_19]: https://www.slideshare.net/slideshow/complete-o-snotes-58438300/58438300

[^3_20]: https://www.geeksforgeeks.org/operating-systems/difference-between-microkernel-and-monolithic-kernel/



# Unit 3: Process Management



## High-Level Overview

Process Management covers how the Operating System creates, schedules, synchronizes, and organizes processes and threads, ensuring efficient resource usage, safe concurrent execution, and deadlock-free multitasking. Mastery in this unit is fundamental for understanding multitasking, system responsiveness, and reliability in modern computing systems.[^4_1][^4_6][^4_7]

***

## Why This Unit Matters in OS

- Enables multitasking—running many applications/processes at once.
- Foundation for efficient CPU utilization and responsiveness.
- Necessary for understanding concurrency, synchronization, and deadlock avoidance.
- Direct preparation for jobs/roles in software engineering, system design, and troubleshooting.

***

## Detailed Section-Wise Notes

### System View: Process and Resources

- **Process:** A program in execution, with dedicated resources: CPU time, memory, I/O, open files.
- **Process Abstraction:** OS abstracts running programs as processes, tracking each via a **Process Control Block (PCB)** containing state, program counter, registers, etc..[^4_6][^4_7][^4_8]
- **Resources:** The OS mediates access to hardware (shared among processes), preventing conflicts and optimizing allocation.
- **Hierarchy:** Parent (creator) and child (spawned) processes—a tree with relationships and permissions.


#### PCB (Process Control Block) Diagram (Text Form):

```
+---------------------------------+
| Process ID (PID)                |
| State (Ready/Running/Waiting)   |
| Program Counter                 |
| CPU Registers                   |
| Memory Pointers                 |
| Open Files List                 |
| Parent/Child Links              |
| Scheduling Info (Priority etc.) |
+---------------------------------+
```


***

### Process Hierarchy Example

- Parent process (`init`, `systemd`, or shell) spawns multiple child processes (editors, browser, compiler jobs).
- UNIX: `ps -f` shows parent/child relationship.
- Code Example (POSIX C):

```c
#include <stdio.h>
#include <unistd.h>
int main() {
  pid_t pid = fork();
  if (pid == 0)
    printf("Child process (PID=%d)\n", getpid());
  else
    printf("Parent process (PID=%d)\n", getpid());
  return 0;
}
```


***

### Threads \& Threading Issues

#### Thread Concepts

- **Thread:** Lightweight sub-unit of a process; shares code, data but has separate registers/counters.
- **Advantages:** Faster context switch, easier parallelism, shared memory space.
- **Issues:** Race conditions, deadlocks, resource sharing, thread safety.


#### Thread Libraries

- POSIX pthreads (`pthread_create`, `pthread_join`).
- Java Threads (`Runnable`, `Thread` class).
- Windows Threads (Win32 API `CreateThread`).


#### Pseudocode Example Using Threads

```c
#include <pthread.h>
void* run(void* arg) { /* Thread action */ }
int main() {
  pthread_t tid;
  pthread_create(&tid, NULL, run, NULL);
  pthread_join(tid, NULL);
}
```


#### Shell Demo

```bash
top     # See threads via column
ps -Lf  # List threads for specific process
```


***

### Process Scheduling

#### Fundamentals

- **Scheduler:** OS module that picks the next process/thread for CPU execution.
- **Scheduling Types:**
    - **Non-Preemptive:** Process continues until completion/voluntary yield (e.g., FCFS, SJF).
    - **Preemptive:** OS interrupts and assigns CPU to another process after a time slice or event (e.g., Round Robin, Priority Scheduling).

***

#### Major Scheduling Algorithms \& Examples

| Algorithm | Preemptive? | Key Points | Example |
| :-- | :-- | :-- | :-- |
| FCFS | No | Simple, order of arrival | Jobs: P1-P2-P3 |
| SJF | No/Yes | Shortest job next | Burst time based |
| RR | Yes | Time slice shared | Quantum: 4ms |
| Priority | Yes/No | Highest priority first | Static/dynamic |

##### Example Walkthrough: FCFS

Processes: P1=5ms, P2=3ms, P3=2ms
Order: P1→P2→P3
Gantt Chart:


| Time | 0 | 5 | 8 | 10 |
| :-- | :-- | :-- | :-- | :-- |
| Proc | P1 | P2 | P3 |  |

**Average Waiting:** (0+5+8)/3 = 4.33ms

##### Example Walkthrough: RR (Quantum=2ms)

Jobs: P1=4ms, P2=3ms, P3=2ms
Gantt order: P1(0-2), P2(2-4), P3(4-6), P1(6-8), P2(8-9)
**Table**


| Process | Wait Time | Completion Time |
| :-- | :-- | :-- |
| P1 | (0+4) | 8 |
| P2 | (2) | 9 |
| P3 | (4) | 6 |


***

### Concurrency and Processes

- **Concurrent Processes:** Multiple processes executing (overlapping in time).
- **Context Switch:** Saving/restoring process state during CPU switch.
- **Race Conditions:** Occurs when multiple processes/threads manipulate shared data. Outcome depends on timing.


#### Shell Example

```bash
ps -e -o pid,ppid,stat,cmd
echo "Concurrent jobs: "
sleep 5 &
sleep 3 &
jobs
```


***

### Critical Section and Semaphores

#### The Critical Section Problem

- Critical section: Code where a process/thread accesses shared resources.
- Challenge: Ensure only one process/thread enters critical section at a time (mutual exclusion).
- **Classic Example:** Bank ATM software updating the same account balance concurrently.


#### Solution: Semaphores

- **Semaphore:** Integer variable for synchronizing access. Operations: `wait(P)` and `signal(V)`.
- **Binary Semaphore:** 0 or 1 (like a lock); **Counting Semaphore:** General integer value.


#### Pseudo-code Semaphore Demo

```c
semaphore mutex=1;
ProcessA:
wait(mutex);
  // enter critical section
signal(mutex);

ProcessB:
wait(mutex);
  // enter critical section
signal(mutex);
```


***

### Interprocess Communication (IPC) Methods

- **Shared Memory:** Fastest; processes share a region.
- **Message Passing:** Send/receive messages via pipes, queues, sockets.
- **Signals:** Asynchronous notifications (e.g., `kill -SIGTERM`).


#### Shell Example

```bash
mkfifo mypipe
echo "hello" > mypipe &
cat < mypipe &
```

Pipes: Links output of one process to input of another.

***

### Deadlocks

#### What is a Deadlock?

- Situation: Two or more processes stuck waiting for each other’s resources, unable to proceed.
- Four Common Conditions:

1. Mutual Exclusion
2. Hold and Wait
3. No Preemption
4. Circular Wait


#### Deadlock Avoidance/Detection

- **Banker’s Algorithm:** Safely allocates resources to avoid unsafe states.
- **Resource Allocation Graphs:** Visualize resource-process relationships.


#### Banker’s Algorithm Table (Example):

| Process | Max Need | Allocation | Available | Need |
| :-- | :-- | :-- | :-- | :-- |
| P1 | 7 | 5 | 3 | 2 |
| P2 | 4 | 2 |  | 2 |
| ... | ... | ... |  | ... |


***

## Real-World Analogy Explanation

- **Traffic Intersection:** Each vehicle (process) wants to cross—traffic signals (semaphores) give permission and prevent deadlock (traffic jam).
- **Restaurant:** Waiter ensures only one customer (process) gets served at a time to avoid confusion (race conditions).
- **Bank Counter:** Multiple customers (processes) wait for their turn (scheduling); deadlocks when all counters are locked waiting for forms/resources.

***

## OS Internal Technical Explanation

- OS tracks each process/thread via PCB and scheduling tables.
- Spawns new processes using system calls (fork/exec).
- Allocates CPU via scheduling (context switch).
- Uses synchronization primitives (semaphores, monitors) to avoid data corruption.
- Detects/handles deadlock scenarios.

***

## Code Examples and Terminal Demos

#### Process Control

```c
#include <sys/types.h>
#include <unistd.h>
int main() {
  fork(); // Creates child
  execv("/bin/ls", NULL); // Replaces process image with 'ls'
}
```


#### See all system processes

```bash
ps -ef
top
kill <pid>
```


#### Working with threads (POSIX)

```c
#include <pthread.h>
void* threadFn(void* arg) { /* ... */ }
pthread_t tid;
pthread_create(&tid, NULL, threadFn, NULL);
pthread_join(tid, NULL);
```


#### IPC using pipes

```bash
echo "Hello World" | wc -c
```

Counts length via pipe from `echo` to `wc`.

***

## Tables and Comparison Charts

### Preemptive vs Non-Preemptive Scheduling

| Type | CPU Control | Context Switch | Flexibility | Examples |
| :-- | :-- | :-- | :-- | :-- |
| Non-Preemptive | Process keeps CPU | Fewer | Less | FCFS, SJF |
| Preemptive | OS can force switch | More | High | RR, Priority |

### IPC Methods

| Method | Speed | Complexity | Use Case |
| :-- | :-- | :-- | :-- |
| Shared Memory | Fastest | Harder sync | Databases, OS kernels |
| Pipes | Medium | Simple | UNIX shell scripts |
| Message Q | Medium | Medium | Distributed systems |
| Signals | Asynch | Simple | OS events |


***

## Algorithms with Solved Examples

#### SJF Scheduling Example

Jobs: P1=6ms, P2=2ms, P3=8ms, P4=3ms
Sorted: P2 (2), P4 (3), P1 (6), P3 (8)

Gantt Chart:


| Time | 0 | 2 | 5 | 11 | 19 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Proc | P2 | P4 | P1 | P3 |  |

Waiting time calculation per job.

***

#### Banker’s Algorithm Step-by-step

Resources: 10
Allocated: P1=5, P2=3, Available=2
Maximum need: P1=7, P2=4

Check if the available resources allow possible completion without deadlock. Simulate resource allocation and release.

***

## Exam-style Questions

### Short

1. Define process and thread.
2. What is a PCB?
3. List four conditions necessary for deadlock.
4. Differentiate between preemptive and non-preemptive scheduling.
5. Give two examples of IPC.

### Long (8–10 marks)

1. Explain the process states with a neat diagram. How does the OS perform context switching?
2. Describe semaphores. How do they solve the critical section problem?
3. Compare and contrast various scheduling algorithms with solved examples.
4. Explain the causes of deadlocks and discuss methods for detection, avoidance and recovery.

***

## Viva Questions

1. How does fork() differ from exec()?
2. What is context switching?
3. Name two thread libraries.
4. What is a critical section?
5. In Banker’s Algorithm, how is safe state determined?

***

## MCQs

1. Which system call spawns a new process?
a) exec()
b) fork()
c) exit()
d) wait()
**Ans:** b) fork()
2. Semaphore is used to:
a) Schedule processes
b) Prevent deadlocks
c) Synchronize processes
d) Allocate memory
**Ans:** c) Synchronize processes
3. Round Robin is:
a) Preemptive
b) Non-preemptive
c) Hybrid
d) None
**Ans:** a) Preemptive
4. Processes are represented by:
a) PCB
b) MCB
c) TCB
d) PDB
**Ans:** a) PCB

***

## Summary Notes (Revision/Mind-Map)

- **Process:** Program in execution, resources handled by OS.
- **PCB:** Tracks state, registers, memory, open files.
- **Scheduling:** FCFS, SJF, RR, Priority (preemptive/non-preemptive).
- **Threads:** Lightweight, share address space, can be parallel.
- **IPC:** Shared memory, pipes, message queues, signals.
- **Critical Section:** Shared-resource access, solved with semaphores.
- **Deadlock:** Resource cycles; avoid using safe allocation (Banker’s Algorithm).
- **Essential Shell/Commands:** `ps`, `top`, `kill`, `jobs`, `echo | wc`, pipes, `pthread_create` (C), thread demo.
- **Key diagrams:** Process states, PCB, scheduling Gantt charts.

***

<span style="display:none">[^4_10][^4_2][^4_3][^4_4][^4_5][^4_9]</span>

<div align="center">⁂</div>

[^4_1]: https://www.geeksforgeeks.org/operating-systems/introduction-of-process-management/

[^4_2]: https://pravin-hub-rgb.github.io/BCA/resources/sem2/operating_sys/unit2/index.html

[^4_3]: https://www.youtube.com/watch?v=iKZJYjqpJI0

[^4_4]: https://sriindu.ac.in/wp-content/uploads/2023/10/R20CSE2202-OPERATING-SYSTEMS.pdf

[^4_5]: https://testbook.com/operating-system/process-management-in-operating-system

[^4_6]: https://pwskills.com/blog/process-management-in-operating-system/

[^4_7]: https://www.tutorialspoint.com/operating_system/os_processes.htm

[^4_8]: https://aissmspoly.org.in/wp-content/uploads/2020/01/Process-Management.pdf

[^4_9]: https://www.geeksforgeeks.org/operating-systems/introduction-of-operating-system-set-1/

[^4_10]: https://nptel.ac.in/courses/106105214


---


# Unit 4: Memory Management



## High-Level Overview

Memory Management in operating systems determines how processes access memory, how memory is allocated/deallocated, and how virtual address spaces enable multitasking and resource protection. This underpins system speed, stability, and multitasking ability.[^5_1][^5_2][^5_4]

***

## Why This Unit Matters

- Ensures processes run without interfering with each other.
- Allows systems to multitask, access more memory than physically present (virtual memory).
- Efficient strategy choices prevent memory wastage and system crashes.
- Essential for interviews in system programming \& kernel design.

***

## Detailed Section-Wise Notes

### Physical and Virtual Address Space

- **Physical Address Space:** Actual addresses in RAM.
- **Virtual Address Space:** Abstracted address space for processes; translated to physical addresses by **Memory Management Unit (MMU)** using page/segment tables.[^5_2][^5_6]


#### Technical Example:

A word processor’s virtual address 0x00001234 maps to a physical RAM address (e.g., 0x9C01234) via the page table.

***

### Memory Allocation Strategies

#### Fixed Partition Allocation

- Memory is split into equal-size fixed partitions at boot time.
- Each partition can hold one process.
- **Internal Fragmentation:** If a process is smaller than its partition, unused memory is wasted.[^5_3][^5_4][^5_1]
- Analogy: Like a parking lot with only large slots; small cars waste space.


#### Variable Partition Allocation (Dynamic)

- Memory is divided into variable-size partitions.
- Fits the process size, minimizing internal fragmentation.
- **External Fragmentation:** Small chunks of free memory scattered—can’t fit big requests.
- Analogy: Restaurant tables pushed together or apart for different groups.


#### Allocation Algorithms (Placement Strategies)

| Algorithm | Description |
| :-- | :-- |
| First Fit | Picks first block big enough. Fast, may fragment. |
| Best Fit | Smallest block that fits. Saves space, slow. |
| Worst Fit | Largest available block. Leaves big chunks. |
| Next Fit | Like first fit, starts after last alloc spot. |


***

### Paging

- Divides memory and process address space into fixed-size blocks (**pages** and **frames**).
- Eliminates external fragmentation (any page can go in any frame).
- Uses **page tables** for mapping.[^5_4][^5_2]
- Analogy: Library shelves of equal size—books (pages) can go anywhere.

**Paging Table Example:**


| Page \# | Frame \# |
| :-- | :-- |
| 0 | 5 |
| 1 | 7 |
| 2 | 3 |
| 3 | 1 |

Process’s page 2 is found in RAM frame 3.

#### Paging Demo (Linux):

```bash
free -m      # See used/available memory, swap (virtual)
vmstat       # View virtual memory stats
cat /proc/[pid]/maps  # Check process page mappings
ulimit -v    # Limit virtual memory for shell session
```


***

### Segmentation

- Memory divided into segments (code, data, stack, etc.), variable sizes.
- Each segment has segment number and offset.
- Reduces internal fragmentation, but can suffer external fragmentation.[^5_6][^5_2]
- Analogy: Apartment with rooms of different sizes for different purposes.

**Segment Table Example:**


| Segment \# | Base Address | Limit (Length) |
| :-- | :-- | :-- |
| 0 | 1000 | 500 |
| 1 | 2000 | 200 |
| 2 | 2500 | 120 |

Virtual address = Segment \# + offset → physical address computed as base + offset.

***

### Virtual Memory

- Allows processes to use more memory than physically available, using secondary storage (hard disk/SSD) for swap space.
- **Demand Paging:** Loads pages as needed, swaps old pages out.
- Runs larger programs, multitasks smoothly.
- Analogy: Overflow bookshelf—borrow storage from neighbor (disk).


#### How Virtual Memory Works (Step-by-Step):

1. Process requests memory.
2. OS checks if page is in RAM (page table, present bit).
3. If missing, triggers **page fault**, loads required page from disk.
4. Swaps out old page if RAM is full, updates page table.

**Linux commands:**

```bash
free -h
cat /proc/swaps
```


***

## Real-World Analogy Explanation

- **Factory:** Workbenches are RAM. If benches are full, use storage closets (virtual memory swap).
- **Bank Counter:** Customers (processes) get counter space (memory partitions/pages); some are reassigned as demand changes.
- **Restaurant:** Small/large tables (fixed/variable), spare tables taken from storage if crowd increases (virtual memory).

***

## OS Internal Technical Explanation

- OS uses a **fence register** or **MMU** to keep programs isolated in their address spaces.
- Tracks allocated/free memory blocks with bitmap, linked list, or tables.
- After process ends, memory is marked free in OS records, possibly compacted to reduce fragmentation.

***

## Code Examples

#### Show Process Memory Layout (Linux):

```bash
cat /proc/self/maps
```


#### Allocate Memory in C (Dynamic Alloc):

```c
#include <stdlib.h>
int* arr = (int*)malloc(100 * sizeof(int)); // Allocates 100 ints
free(arr); // Deallocates memory
```


***

## Tables and Comparison Charts

### Paging vs Segmentation

| Feature | Paging | Segmentation |
| :-- | :-- | :-- |
| Block Size | Fixed-size (pages) | Variable-size (segments) |
| Fragmentation | Internal only | External only |
| Address Mapping | Page table | Segment table |
| Analogy | Same size shelves | Custom size rooms |


***

### Fixed vs Variable Partition

| Feature | Fixed Partition | Variable Partition |
| :-- | :-- | :-- |
| Partition Size | Equal/fixed | Dynamic/varies |
| Fragmentation | Internal (wasted) | External (scattered holes) |
| Efficiency | Simple | More memory efficient |


***

## Algorithms with Solved Examples

#### First Fit (Placement)

Memory blocks: [100KB, 500KB, 200KB, 300KB]
Process request: 215KB
Assign to 500KB (First fitting block)

#### Paging Table Resolution Example

Logical address: Page = 2, Offset = 45
Look up page table: Page 2 → Frame 4
Physical address = Frame 4 base + 45

#### Segmentation Example

Request: Segment 1, Offset 50
Segment table: Segment 1 starts at 1000, limit 200
Physical address = 1000 + 50 = 1050

***

## Exam-Style Questions

### Short

1. Define physical and virtual address space.
2. What is a memory partition? Differentiate fixed and variable partitions.
3. Explain internal vs external fragmentation.
4. What is paging? List its advantages.
5. Give one paging and one segmentation example.

### Long (8–10 marks)

1. Describe paging and segmentation in detail with diagrams and comparisons.
2. Explain how virtual memory works. What are advantages over physical memory only?
3. Compare and contrast memory allocation strategies; provide algorithms and sample placements.
4. Discuss fragmentation issues and solutions in modern OS.

***

## Viva Questions

1. What is the role of MMU in address translation?
2. How does paging differ from segmentation?
3. Explain the process of handling a page fault.
4. What is internal fragmentation?
5. Why is compaction used? When?

***

## MCQs

1. Which allocation strategy divides memory into equal-size blocks?
a) Paging
b) Fixed Partitioning
c) Variable Partition
d) Segmentation
**Ans:** b) Fixed Partitioning
2. Paging mainly eliminates:
a) Internal fragmentation
b) External fragmentation
c) Both
d) None
**Ans:** b) External fragmentation
3. In virtual memory, page fault causes:
a) Program crash
b) Fetch page from disk
c) Memory overflow
d) Memory compaction
**Ans:** b) Fetch page from disk
4. Which is a non-contiguous memory technique?
a) Single partition
b) Segmentation
c) None
d) Both
**Ans:** b) Segmentation

***

## Summary Notes (Revision/Mind-Map)

- **Physical vs. Virtual Address:** Real memory vs abstraction.
- **Partitioning:** Fixed—always same size, Variable—adjusts per process.
- **Paging:** Fixed blocks, eliminates external fragmentation, page tables.
- **Segmentation:** Variable blocks, segment tables.
- **Virtual Memory:** Uses disk as backup RAM, supports multitasking.
- **Algorithms:** First fit, best fit, next fit, worst fit.
- **Essential commands:** `free -m`, `vmstat`, `cat /proc/maps`, `ulimit -v`.
- **Key diagrams:** MMU mapping, paging table, segment table.
- **Key terms:** Fragmentation, compaction, page fault, demand paging.



<span style="display:none">[^5_10][^5_5][^5_7][^5_8][^5_9]</span>

<div align="center">⁂</div>

[^5_1]: https://www.geeksforgeeks.org/operating-systems/memory-management-in-operating-system/

[^5_2]: https://www.tutorialspoint.com/operating_system/os_memory_management.htm

[^5_3]: https://www.coursera.org/articles/memory-management

[^5_4]: https://herovired.com/learning-hub/blogs/memory-management-in-os/

[^5_5]: https://www.vbspu.ac.in/e-content/Memory.pdf

[^5_6]: https://www.scribd.com/document/376888781/Operating-System-Memory-Management

[^5_7]: https://en.wikipedia.org/wiki/Memory_management

[^5_8]: https://www.youtube.com/watch?v=8uVzJwgJp5I

[^5_9]: https://sriindu.ac.in/wp-content/uploads/2023/10/R20CSE2202-OPERATING-SYSTEMS.pdf

[^5_10]: https://www.geeksforgeeks.org/operating-systems/operating-systems/


---


# Unit 5: File and I/O Management


## High-Level Overview

File and I/O Management deals with organizing files, directory structures, space allocation, and device communication. It is crucial for data persistence, efficient access, and hardware interaction in any computer system.[^6_1][^6_5][^6_8]

***

## Why This Unit Matters

- Enables systematic storage and access to user/program data.
- Prevents data loss and optimizes disk utilization.
- Makes file sharing, security, and hardware communication possible.

***

## Detailed Section-Wise Notes

### Directory Structure

- **Single-Level:** All files in one directory; simple but poor scalability.
- **Two-Level:** Each user gets a separate directory, reducing conflicts.
- **Tree Structure / Hierarchical:** Directory tree with root, branches, and leaves; files grouped logically.
- **Acyclic Graph:** Files shared via links, visible in multiple directories.
- **General Graph:** Allows cycles, but complicates management.


#### Example Diagram (Text Form):

```
root
 ├── user1/
 │    ├── docs/
 │    └── images/
 └── user2/
      └── reports/
```


#### Shell Demo:

```bash
ls /
tree /home/user
pwd
mkdir /home/student/projects
```


***

### File Operations

- **Create:** Make a new file.
- **Read/Write:** Access/modify contents.
- **Delete:** Remove file from disk.
- **Append:** Add content to end of file.
- **Rename:** Change filename.
- **Copy:** Duplicate file data.
- **List:** Show files in a directory.
- **Execute:** Run file as program.


#### Example Shell Commands:

```bash
touch file.txt            # Create
cat file.txt              # Read
echo "hello" > file.txt   # Write
mv file.txt file2.txt     # Rename
cp file.txt backup.txt    # Copy
rm file.txt               # Delete
ls                        # List
```


***

### File Allocation Methods

| Method | Description | Diagram/Analogy |
| :-- | :-- | :-- |
| Contiguous | All file blocks stored together; fast access, but fragmentation | Books on consecutive shelves |
| Linked | Each block points to next; blocks can be scattered; good for growing | Treasure hunt with clues |
| Indexed | Special index block points to every file block; efficient random access | Library index card |

#### Example Table:

| File | Start Block | Links/Index |
| :-- | :-- | :-- |
| A | 20 | 21-22-23 |
| B | 7 | 15-20-25 |


***

## Device Management

- **Device Drivers:** Software bridges to control hardware (printers, disks, etc.).
- **Buffering:** Temporary data storage for smooth I/O.
- **Spooling:** Queue for devices (like printers) to handle jobs sequentially.
- **Device Table:** OS tracks all devices, their type, and status.


#### Shell Demo:

```bash
lsblk      # List block devices
lspci      # List PCI devices
dmesg      # Device-related kernel messages
```


***

## Real-World Analogy Explanation

- **Library Directory:** Shelves for each genre (directories), books are files; index cards help find any book.
- **Post Office:** Each mailbox (directory) contains people's mail (files); sorting ensures quick delivery/access.

***

## OS Internal Technical Explanation

- **File System:** Manages naming, allocation, access rights; enforces rules and ensures safety.
- **Mounting:** Connecting file systems (external disks) for use.

***

## Code Examples

#### Read/Write File in C

```c
#include <stdio.h>
int main() {
  FILE *file = fopen("test.txt", "w");
  fprintf(file, "Hello OS");
  fclose(file);
  return 0;
}
```


#### Bash Demo

```bash
echo "OS Notes" >> notes.txt
cat notes.txt
```


***

## Tables and Comparison Charts

### Directory Structures Comparison

| Structure | Pros | Cons |
| :-- | :-- | :-- |
| Single-Level | Simple | Name clash, no user separation |
| Two-Level | User isolation | No group sharing |
| Tree | Hierarchical | More complex |
| Acyclic Graph | Shared files | Complicated links |

### File Allocation Methods Comparison

| Method | Speed | Fragmentation | Random Access | Growth | Example |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Contiguous | Fast | External | Yes | No | ISO files |
| Linked | Medium | None | No | Yes | .log files |
| Indexed | Fastest | None | Yes | Good | Large DB files |


***

## Algorithms with Solved Examples

#### Indexed Allocation Example

- File B’s index block:[^6_10][^6_11][^6_12][^6_13]
- To read 3rd block: Go to index→block 20[^6_14]

***

## Exam-Style Questions

### Short

1. List three directory structures.
2. What is contiguous file allocation?
3. List two file operations performed by OS.
4. Mention one advantage and one disadvantage of linked allocation.

### Long (8-10 marks)

1. Compare and explain different directory and file allocation methods with diagrams.
2. Discuss how device management and buffering help efficient I/O management.
3. Explain access methods for files and directories with examples.

***

## Viva Questions

1. What is an index block in file allocation?
2. How does OS manage external devices?
3. What is buffering?
4. Which allocation is best for sequential file access?

***

## MCQs

1. Which directory structure best supports file sharing?
a) Tree    b) Acyclic Graph    c) Two-Level    d) Single-Level
**Ans:** b) Acyclic Graph
2. Spooling is used for:
a) File allocation    b) Device management    c) Security    d) Sorting
**Ans:** b) Device management
3. Which method is best for random access?
a) Contiguous    b) Linked    c) Indexed    d) None
**Ans:** c) Indexed
4. Device drivers are:
a) Hardware    b) System software    c) Application software    d) User program
**Ans:** b) System software

***

## Summary Notes (Revision/Mind-Map)

- **Directory Structures:** Single, two-level, tree, acyclic, graph.
- **File Allocation:** Contiguous, Linked, Indexed.
- **Device Management:** Drivers, buffering, spooling.
- **Common commands:** `ls`, `mkdir`, `cat`, `lsblk`, `lspci`, `dmesg`.
- **Key diagrams:** Directory tree, file allocation blocks, index block.

***

# Unit 6: Protection and Security


***

## High-Level Overview

Protection and Security mechanisms safeguard system resources against unauthorized access, errors, or attacks. This includes policies, techniques for authentication, and internal authorization systems.

***

## Why This Unit Matters

- Ensures user privacy, data confidentiality, and system reliability.
- Fundamental for safe operation, compliance, and trust in digital platforms.

***

## Detailed Section-Wise Notes

### Policy \& Mechanisms

- **Policies:** Rules defining "who can do what" (e.g., access control lists, permissions).
- **Mechanisms:** Tools and methods enforcing these rules, such as passwords, encryption, locks.

***

### Authentication

- **Authentication:** Verifying user identity before granting access (password, biometrics).
- **Multi-factor:** Using two or more checks (password + phone OTP).
- Shell demo:

```bash
whoami
id
```


***

### Internal Access Authorization

- **Access Matrix/Table:** Specifies permitted operations for users on files/devices.
- **Subject:** Active entity (user, process).
- **Object:** Passive item (file, device).
- **Operations:** Read, write, execute, delete.

**Access Matrix Example:**


|  | File1 | File2 | Printer |
| :-- | :-- | :-- | :-- |
| Alice | RW | - | X |
| Bob | - | RW | - |

- **Permission Bits:** Unix: `ls -l` shows rwx bits for owner/group/others.

***

## Real-World Analogy Explanation

- **Bank Vault:** Access policies (only staff) enforced by locks, cameras, and codes (mechanisms).
- **Office Building:** Key cards (authorization), biometric scanners (authentication).

***

## OS Internal Technical Explanation

- OS checks access rights before all operations.
- Uses permission tables, tokens, or ACLs (access control lists).

***

## Code Example

```bash
id                # See current user identity
chmod 600 secrets.txt   # Set file to private
```


#### C Pseudocode

```c
if (user == "admin") {
    allow_access();
} else {
    deny_access();
}
```


***

## Tables and Comparison Charts

### Access Matrix vs ACL vs Capability Lists

| Method | Description | Pros | Cons |
| :-- | :-- | :-- | :-- |
| Access Matrix | Table for all users \& objects | Centralized | Can be sparse/large |
| ACL | List per object (file) | Fine-grained | Hard to manage users |
| Capability | List per user/process | Scalable | Can be hard to audit |


***

## Exam-Style Questions

### Short

1. What is the difference between authentication and authorization?
2. Name two mechanisms for protecting files.
3. What is an access matrix?
4. How does the OS enforce policy rules?

### Long (8–10 marks)

1. Describe protection mechanisms in the OS with diagrams and practical examples.
2. Discuss authentication techniques widely used in operating systems.
3. Compare access control strategies in Unix and Windows.

***

## Viva Questions

1. What are permission bits in Unix?
2. Define the principle of least privilege.
3. What is multi-factor authentication?
4. Give one example of an access control mechanism.

***

## MCQs

1. Authentication ensures:
a) Correct user identity    b) Access denial   c) File deletion    d) Encryption
**Ans:** a) Correct user identity
2. Which mechanism sets file permissions in Unix?
a) chmod    b) cat    c) cd    d) mkdir
**Ans:** a) chmod
3. Access control lists are associated with:
a) Process    b) File    c) User    d) Device
**Ans:** b) File
4. Tokens are used for:
a) Device management    b) Secure user sessions    c) Scheduling   d) Paging
**Ans:** b) Secure user sessions

***

## Summary Notes (Revision/Mind-Map)

- **Protection:** Enforcing rules via policies/mechanisms.
- **Authentication:** User checks (login, password, biometrics).
- **Authorization:** OS checks permissions before granting access.
- **Access Matrix:** Table mapping users and resource rights.
- **Common commands:** `whoami`, `ls -l`, `chmod`, `id`.
- **Key diagrams:** Access matrix, permission bits layout.


<span style="display:none">[^6_2][^6_3][^6_4][^6_6][^6_7][^6_9]</span>

<div align="center">⁂</div>

[^6_1]: https://www.geeksforgeeks.org/operating-systems/file-allocation-methods/

[^6_2]: https://www.scaler.com/topics/file-allocation-methods-in-os/

[^6_3]: https://www.ijcsit.com/docs/Volume 7/vol7issue2/ijcsit2016070228.pdf

[^6_4]: https://www.slideshare.net/slideshow/directory-implementation-and-allocation-methods/233149090

[^6_5]: https://study.madeeasy.in/cs-it/file-allocation-methods/

[^6_6]: https://ebooks.inflibnet.ac.in/csp3/chapter/file-allocation-methods/

[^6_7]: https://www.scribd.com/document/898180879/OS-FILE-ALLOCATION-METHODS

[^6_8]: https://www.geeksforgeeks.org/operating-systems/structures-of-directory-in-operating-system/

[^6_9]: https://www.youtube.com/watch?v=gK6L3v1b8AM

[^6_10]: https://www.geeksforgeeks.org/operating-systems/monolithic-kernel-and-key-differences-from-microkernel/

[^6_11]: https://www.geeksforgeeks.org/operating-systems/kernel-in-operating-system/

[^6_12]: https://www.geeksforgeeks.org/operating-systems/different-approaches-or-structures-of-operating-systems/

[^6_13]: https://pwskills.com/blog/process-management-in-operating-system/

[^6_14]: https://mrcet.com/downloads/digital_notes/CSE/II%20Year/OPERATING%20SYSTEMS%20%20NOTES%20R18.pdf

