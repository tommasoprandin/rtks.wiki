# WCET Times

WCET have been obtained using the time abstraction provided by the Ada runtime (`Ada.Execution_Time`).
The worst case is obtained by picking the maximum among 100 jobs of the task.

### Activation Log Reader

| Operation | Time (s) |
| - | - |
| Small Whetstone | 0.141883950 |
| AL Read | 0.000001267 |
| ALR Read | 0.000003256 |
| Put Line | 0.000008222 |

### External Event Server

| Operation | Time (ns) |
| - | - |
| AL Write | 0.000001678 |
| EES Write | 0.000003322 |

### On-Call Producer

| Operation | Time (ns) |
| - | - |
| RB Extract | 0.000001361 |
| Extract Workload | ?? |
| Small Whetstone | 0.142587739 |
| Put Line | 0.000007406 |

### Regular Producer

| Operation | Time (ns) |
| - | - |
| Small Whetstone | 0.140645206 |
| Due Activation | 0.000001344 |
| RB Deposit | 0.000003583 |
| OCP Activation | 0.000001700 |
| Check Due | 0.000001372 |
| ALR Signal | 0.000006922 |

### Systick

### ISR Switch

### Delay Until

### Signal RTIC

### Task Semaphore

### Event Queue
