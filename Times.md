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