# CPU Time Slices and Thread Scheduling

The CPU allocates time slices through **time-division multitasking**, managed
by the operating system kernel's scheduler.

There are usually far more active software tasks than physical CPU cores.
Modern operating systems require time slicing to keep those tasks progressing
and to prevent one task from monopolizing a processor.

## 1. The Illusion of Simultaneous Execution

An 8-core computer can physically execute only 8 instruction streams at the
same instant. However, an operating system may run thousands of threads from
browsers, background services, audio drivers, IDEs, and OS processes.

The scheduler assigns each thread a small CPU window, called a **quantum** or
**time slice**, typically ranging from 10 to 100 milliseconds. It switches
rapidly between threads, creating the illusion that applications run
simultaneously.

This process of switching execution between threads is called a **context
switch**.

> **Question 1:** Why can a computer appear to run many applications
> simultaneously when it has fewer cores than active threads?

> **Question 2:** What is a context switch?

## 2. Preventing Thread Starvation and System Freezes

Without time slicing, a thread with an infinite loop or a massive calculation
could continuously occupy a CPU core.

Modern operating systems use **preemptive multitasking** to ensure fairness:

- A hardware timer interrupt fires when a thread's time slice expires.
- The OS scheduler pauses the thread.
- The CPU core is assigned to another waiting thread.
- No single program can continuously hog the processor or lock up the machine.

> **Question 3:** What happens when a thread's time slice expires?

## 3. Maintaining User Interface Responsiveness

High-priority threads, such as UI threads, mouse handlers, and audio playback
threads, require quick access to the CPU.

- Keyboard and mouse interrupts notify the scheduler that an interactive task
  needs CPU time.
- The scheduler can grant a short time slice to the UI thread promptly.
- Without time slicing, a background worker could run continuously and freeze
  the mouse cursor or stop windows from repainting.

> **Question 4:** Why does time slicing improve UI responsiveness?

## Default Time Slice Durations

Actual time slices vary by operating system, workload, and scheduler settings.
The following are typical values rather than fixed guarantees.

| OS / Environment | Default Time Slice Duration | Notes |
|---|---:|---|
| Windows Desktop (10/11) | Approximately 20-35 ms | Optimized for UI responsiveness. The active foreground application often receives longer slices, approximately 35 ms, than background processes, approximately 20 ms. |
| Windows Server | Approximately 120 ms | Optimized for server throughput. Longer slices reduce context-switching overhead for database and web workloads. |
| Linux (CFS / EEVDF) | 1-10 ms, dynamically | Uses the Completely Fair Scheduler (CFS) or EEVDF since Linux 6.6. The slice duration scales based on the number of runnable tasks. |
| macOS | Approximately 10 ms | Dynamically adjusted according to Quality of Service classes, such as User Interactive or Background. |

> **Question 5:** Which environment usually uses a longer time slice:
> Windows Desktop or Windows Server, and why?
