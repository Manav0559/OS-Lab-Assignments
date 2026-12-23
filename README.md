# xv6 OS Labs

Operating Systems lab work by Manav Singla (2402MC02): kernel changes, new system calls and test programs on the xv6 teaching kernel.
Assignments 5–7 are built on **xv6-riscv** (riscv64, `qemu-system-riscv64`); assignments 8–10 are built on **xv6-public** (x86, `qemu-system-i386`).

| Folder | xv6 | What it implements | New system calls |
|---|---|---|---|
| [Assignment_05](Assignment_05) | riscv | Shared page between processes; Peterson's algorithm, producer–consumer, readers–writers, dining philosophers | `shm_get`, `sem_init`, `sem_wait`, `sem_signal` |
| [Assignment_06](Assignment_06) | riscv | Banker's algorithm, deadlock detection, resource ordering (bad vs fixed), deadlock with real semaphores | none (reuses Assignment 5) |
| [Assignment_07](Assignment_07) | riscv | Kernel threads (`clone`/`join`, per-thread trapframes), counting semaphores on `sleep`/`wakeup`, priority scheduler with aging | `clone`, `join`, `sem_init`, `sem_wait`, `sem_signal`, `set_priority`, `get_priority` |
| [Assignment_08](Assignment_08) | x86 | VA→PA translation, free-page accounting, two-level page-table dump, lazy heap allocation with a page-fault handler | `va2pa`, `getmeminfo`, `vmprint` |
| [Assignment_09](Assignment_09) | x86 | Page-table printing, lazy allocation with per-process fault counting, FIFO vs LRU page replacement | `vmprint`, `getfaults` |
| [Assignment_10](Assignment_10) | x86 | Allocator statistics, `vtop` translation, read-only pages and write faults, FIFO vs LRU vs Optimal replacement | `memstats`, `vtop`, `pageinfo`, `setreadonly` |

Each folder holds the modified kernel files (or per-file diffs against upstream xv6), the user-space test programs, screenshots and raw QEMU logs, a report, and its own README with build and run steps.
