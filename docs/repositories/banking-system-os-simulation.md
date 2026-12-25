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
