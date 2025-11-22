Day 1 — Write your own ls (syscalls only)

Use opendir, readdir, stat.

Day 2 — Write your own cp

Use open, read, write, close.

Day 3 — Mini shell

Supports: running commands, exit, cd, simple fork+exec.

Day 4 — Thread basics

Create threads, print thread IDs, join, detach.

Day 5 — Simple memory dumper

Loop through your process’s memory segment boundaries from /proc/self/maps.

Day 6 — x86 disasm explorer

Use objdump -d and write code that prints addresses of functions, experiment with calling conventions.

Day 7 — Segmentation demo

Print CS, DS, SS using inline asm.

Day 8 — Trap handler demo (user space)

Set custom SIGSEGV handler using sigaction() and print fault address.

Day 9 — Page table viewer (Linux)

Parse /proc/self/pagemap for a given virtual address → print physical frame.

Day 10 — Demand paging experiment

Allocate large memory, touch only some pages, measure RSS using /proc/self/statm.

Day 11 — Simple fork bomb simulator

Controlled! Fork limited children, observe process tree + resource consumption.

Day 12 — Basic scheduler visualizer

Create CPU-bound + IO-bound threads, log timestamps, observe scheduling differences.

Day 13 — Context switch counter

Read /proc/self/status → voluntary_ctxt_switches, nonvoluntary.

Day 14 — User-space paging simulator

Implement page table struct + page faults simulation in C.

Day 15 — Minimal ELF parser

Load ELF header and print segments, entry point.

Day 16 — User-space process simulator

Simulate PCB (PID, regs, state) and create a “round-robin” switcher.

Day 17 — Cooperative scheduler

Use setjmp/longjmp to swap “user threads”.

Day 18 — Implement your own fork() in user-space

Copy stack + heap into a new “process struct” → simulate parent/child return values.

Day 19 — Simple pipe implementation

Use real pipe() then your own in-memory circular buffer.

Day 20 — Mutex from scratch

Implement spinlock: while(__sync_lock_test_and_set(...)).

Day 21 — Condition variable

Use pthread mutex + cond to build a bounded buffer.

Day 22 — Producer-consumer queue

Multiple producers/consumers using threads.

Day 23 — Semaphore implementation

Write your own semaphore on top of mutex+cond.

Day 24 — File-backed storage simulator

Implement simple block device on top of a file.

Day 25 — Write a mini filesystem

Block allocation + inode struct + read/write small files.

Day 26 — Journaling demo

Write-ahead-log → simulate crash → replay log.

Day 27 — Ext3-style commit

Write superblock + log + checkpoint, compare with lecture startup log.

Day 28 — Simple access control demo

Implement users, groups, permissions in your mini FS.

Day 29 — Pluggable scheduler

Add FCFS, RR, Priority; switch strategies via CLI flag.

Day 30 — Tiny hypervisor simulator

Simulate VM: nested page tables, trap-on-privilege operations.
