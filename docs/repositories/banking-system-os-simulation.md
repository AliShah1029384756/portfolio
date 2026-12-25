# Banking System — C++ Operating Systems Simulation

> **Record status:** README and source inspected; runtime/build validation remains outstanding.  
> **Primary category:** University & Coursework  
> **Source folder:** https://github.com/AliShah1029384756/university-course-projects/tree/main/Banking%20System  
> **Browser adaptation:** https://alishah1029384756.github.io/AliShah1029384756/demos/university-banking/  
> **Case study:** https://alishah1029384756.github.io/AliShah1029384756/projects/university-banking.html

## Identity and attribution

- **Deliverable:** Console-based banking application combined with operating-systems concept simulations.
- **Course label:** Operating Systems, as identified in the folder README.
- **Individual/team attribution and exact user contribution:** **Unknown — verify**.

## Product summary

A C++ coursework program combining account and transaction workflows with demonstrations of scheduling, memory mapping, file allocation and inter-process communication.

## Verified source scope

README and `Banking.cpp` identify:
- Account creation, enquiry, listing and duplicate-account checks.
- Deposit/withdraw transactions queued for Round Robin scheduling.
- Transaction status and scheduling metrics.
- Memory page loading and memory-map display.
- File Allocation Table simulation and I/O request queue.
- System V message queues, POSIX threads and semaphores.
- Build instructions using g++ with pthread support on Linux/WSL.

## Technology

- C++.
- POSIX threads/semaphores.
- System V IPC message queues.
- Linux/POSIX-oriented build environment.

## Demo boundary

The portfolio browser preview is an educational simulation using fictional data. It does not execute the original C++ program or operating-system APIs.

## Risks and remaining verification

1. Compile and run in a supported Linux/WSL environment.
2. Test transaction ordering, scheduler edge cases, IPC cleanup and resource limits.
3. Review concurrency correctness and shared-state safety.
4. Verify memory/FAT simulation invariants and failure handling.
5. Confirm group attribution and original coursework requirements.
6. Keep the browser demo clearly labelled as a simulation.

## Ranking

**Overall score:** Not assigned.  
**Confidence:** Medium for documented feature scope; runtime and correctness remain unverified.

## Change log

- 2026-12-23 — Initial record created from folder README, source listing and selected C++ source inspection.

### Archive README cross-check — 25 December 2026

The current archive README describes a C++ console coursework simulation combining account operations with Round Robin transaction scheduling, process status, memory-map display, FAT allocation tracking, I/O queue processing and System V message-queue notifications. It documents a Linux/WSL build using g++ and pthreads. This verifies the documented feature inventory only; it does not establish individual authorship, team role, successful compilation or correctness of the simulations. Confirm contribution and run the original program before making stronger claims.

### Direct C++ source audit — 25 December 2026

Inspected `Banking System/Banking.cpp` in addition to the README. The source implements the documented console menu and simulation modules, but several correctness and robustness limits should be recorded:

- **Transaction validation:** deposit/withdraw amounts are not checked for positivity. A negative withdrawal can increase an account balance because the code subtracts the supplied amount; negative deposits can reduce it. The transaction type is also not explicitly rejected if it is neither `D` nor `W` before the status is set to Completed.
- **Queue feedback:** deposit/withdraw menu helpers print that a transaction was queued even when `createTransaction` rejects an unknown account or a full process table. The menu also sends a success-style IPC notification regardless of whether account creation or transaction queuing succeeded.
- **Scheduler metrics:** the displayed “CPU Utilization” is calculated as total simulated burst time divided by (burst time + summed waiting time). This is not a standard CPU-utilization measure for a single Round Robin schedule and can mislead users. The reported turnaround total is calculated but not displayed. Re-running the scheduler does not reset completed process state, so the second run has no work to schedule.
- **IPC lifecycle:** the message-queue destructor removes the queue with `IPC_RMID`. This may disrupt another process sharing the same key. If sending a notification fails while the queue remains valid, the subsequent blocking receive may wait indefinitely. The program creates a local `progfile` for `ftok`; cleanup and multi-instance behavior are not addressed.
- **Synchronization:** semaphore/mutex initialization and wait/post/lock/unlock return values are not checked. Several account reads and global counters are not protected consistently. The source defines a pthread transaction worker, but the Round Robin path applies transactions directly and does not create worker threads; therefore the presence of pthread APIs does not itself demonstrate concurrent transaction processing.
- **Input and numeric safety:** most `cin` operations do not recover from invalid input. Integer balances and amounts can overflow. Number-of-transactions input is not validated as positive or bounded before iterating, though the process table itself has a fixed capacity.
- **Disk simulation bounds:** `allocateBlocks` writes into a caller-provided array sized to `MAX_BLOCKS_PER_FILE` but does not enforce that size limit itself. Current call sites request one block, but the method is unsafe for larger requests. FAT entries also do not prevent duplicate filenames.
- **Persistence and scope:** account data and simulation state are held in memory; no durable account database or real banking security model is implemented. The FAT, memory map and I/O queue are educational simulations, not actual OS memory/disk management.

These are static code-review findings and inferred failure modes, not runtime-observed failures. No compilation, execution, concurrency test or numerical test was performed in this review. The README's g++/pthread Linux/WSL command remains a documented build instruction, not a verified build result.
