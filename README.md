# xv6 Distributed Resource Allocation System

A **real kernel-level** resource manager running inside the xv6 operating system.
Unlike the Linux TCP simulation, this implementation puts all allocation
algorithms (First-Fit, Load-Balance, Banker's) **inside the xv6 kernel**
as system calls. Processes request and release resources through the kernel,
making this a true OS-level distributed resource manager.

---

## Architecture

```
+-----------------------------------------------------------+
|                   xv6 KERNEL (kernel/rm.c)                |
|                                                           |
|   Resource Manager Module:                                |
|     Available[4] resources (CPU, MEM, DISK, NET)          |
|     Allocation[6][4] per-process tracking                 |
|     MaxNeed[6][4] declared max needs                      |
|                                                           |
|   Allocation Strategies:                                  |
|     FIRST_FIT    - grant if available (low CI)            |
|     LOAD_BALANCE - fairness gate (medium CI)              |
|     BANKER'S     - deadlock-avoidance safety (high CI)    |
|                                                           |
|   Adaptive Mode:                                          |
|     CI < 0.45  -> First-Fit                               |
|     CI < 0.75  -> Load-Balance                            |
|     CI >= 0.75 -> LB + Banker's safety check              |
|                                                           |
|   System Calls:                                           |
|     rm_register(node_id, is_heavy)                        |
|     rm_allocate(node_id, req[4])                          |
|     rm_release(node_id, req[4])                           |
|     rm_status(buf), rm_report(buf)                        |
|     rm_setmode(mode), rm_goodbye(node_id)                 |
+-----------------------------------------------------------+
         ^ syscall interface (ecall) ^
   +-----+----------+
[rmnode 0] [rmnode 1] [rmnode 2..5]  <-- xv6 user processes
                                        each calls rm_allocate()
[rmlaunch]  <-- launcher: forks all 6 nodes + prints report
```

---

## Files

```
xv6_project/
  kernel/
    rm.h          <-- Resource manager header (constants, structs)
    rm.c          <-- Resource manager kernel module (algorithms)
    sysrm.c       <-- System call wrappers (copyin/copyout)
    syscall.h     <-- [MODIFIED] Added syscall numbers 22-29
    syscall.c     <-- [MODIFIED] Added dispatch table entries
    defs.h        <-- [MODIFIED] Added rm function declarations
    main.c        <-- [MODIFIED] Calls rminit() during boot
  user/
    rmnode.c      <-- Node process (equivalent to node.c)
    rmlaunch.c    <-- Launcher (equivalent to launch.sh)
    rmstatus.c    <-- Live status viewer
    user.h        <-- [MODIFIED] Added syscall prototypes
    usys.pl       <-- [MODIFIED] Added syscall stubs
  Makefile        <-- [MODIFIED] Added rm.o, sysrm.o, UPROGS
```

---

## Prerequisites

Install on Ubuntu/WSL:
```bash
sudo apt update
sudo apt install -y build-essential gcc-riscv64-linux-gnu \
    binutils-riscv64-linux-gnu qemu-system-misc
```

---

## Build and Run

```bash
# Build xv6 + resource manager
make clean
make qemu
```

This boots xv6 in QEMU. You'll see the xv6 shell prompt.

---

## Usage (inside xv6 shell)

### Run Adaptive mode (default):
```
$ rmlaunch
```

### Run specific strategy:
```
$ rmlaunch ff         # Pure First-Fit
$ rmlaunch lb         # Pure Load-Balance
$ rmlaunch adaptive   # Adaptive (default)
```

### Run all 3 modes with comparison:
```
$ rmlaunch compare
```

### Check live status (while rmlaunch is running):
```
$ rmstatus
```

---

## What Changed vs Linux TCP Version

| Feature | Linux (TCP) | xv6 (Kernel) |
|---|---|---|
| Resource Manager | User-space server process | Kernel module (rm.c) |
| Communication | TCP sockets on port 9090 | System calls (ecall) |
| Nodes | Separate processes + TCP | fork()+exec() rmnode |
| Algorithms | In rm_server.c | Same code in kernel/rm.c |
| CI formula | Same | Same (integer math) |
| Thresholds | CI_LOW=0.45, CI_HIGH=0.75 | Same |
| Banker's | Safety layer in Adaptive | Same — safety layer only |
| Synchronization | pthread_mutex | xv6 spinlock |
| Timing | usleep(), clock_gettime() | xv6 pause() ticks |
| Random | rand()/srand() | xorshift32 PRNG |
| Math | Floating point | Integer (x1000, x10000) |

**NOTE:** The core allocation logic — CI calculation, strategy switching,
First-Fit, Load-Balance, Banker's safety check, and adaptive fallback —
is **identical** between the two versions. Only the infrastructure changed.

---

## Authors

- V.L.S Amit
- B. Karthikeya Siddhardh
- K. Narotham Reddy
- L. Sai Sadgun
