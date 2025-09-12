# WCET Times

WCET have been obtained by first boosting the priority of the analized task to the maximum value, then acquiring the clock cycles from the Cortex DWT (Debug-Watchdog Trace) peripheral.
The worst case is obtained by picking the maximum among 100 jobs of the task.

### Activation Log Reader

| Operation | Time (ns) |
| - | - |
| Small Whetstone | 31268958 |
| AL Read | 136 |
| ALR Read | 647 |
| Put Line | 8017 |

### External Event Server

| Operation | Time (ns) |
| - | - |
| AL Write | 583 |
| EES Write | 1071 |

### On-Call Producer

| Operation | Time (ns) |
| - | - |
| RB Extract | 303 |
| Extract Workload | 814 |
| Small Whetstone | 8693613 |
| Put Line | 7970 |

### Regular Producer

| Operation | Time (ns) |
| - | - |
| Small Whetstone | 23639488 |
| Due Activation | 214 |
| RB Deposit | 2398 |
| OCP Activation | 2903 |
| Check Due | 208 |
| ALR Signal | 1982 |
| Cancel Deadline | 273 |
| RP Cancel Deadline | 8314 |

### Systick

Worst case: 702 ns (but only on first invocation 0 on others: need to check).

### Systick Overhead

Worst case: 32 ns

### ISR Switch

Worst case: 2732 ns (always the same on all invocation)

### Delay Until

Worst case: 865 ns (always the same)

### Signal RTIC

Worst case: 4160 ns (worst case on first invocation, then always 4029 ns)

### Task Semaphore

Worst case: 4178 ns (worst case on first invocation, then always 4059 ns)

### Event Queue

Worst case: 4101 ns (again on first invocation, then always 3982 ns)

### Spawn Overhead

Worst case: 148 ns (constant for all invocations)

### Context-Switch

Worst case: 166 ns (constant for all invocations)

