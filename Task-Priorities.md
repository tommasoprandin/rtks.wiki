# Task Priorities

The following priorities have been used in the analysis of the system:

| Task | Task Type | Period / Minimum Inter-arrival Time (ms) | Deadline (ms) | Priority |
| - | - | - | - | - |
| On Call Producer | Sporadic | 5000 | 800 | 3 |
| Activation Log Reader | Sporadic | 3000 | 1000 | 5 |
| Regular Producer | Periodic | 1000 | 500 | 7 |
| External Event Server | Sporadic (interrupt) | 5000 | 100 | 11 |
| Interrupt Generator | Periodic | 5000 | 50 | 13 |
| ALR Deadline Watchdog | Sporadic | 3000 | 1000 | 15 |
| OCP Deadline Watchdog  | Sporadic | 5000 | 800 | 15 |
| RP Deadline Watchdog | Periodic | 1000 | 500 | 15 |
| EES Deadline Watchdog | Sporadic (interrupt) | 5000 | 100 | 15 |

## Notes

1. The maximum priority in the system is 16 due to hardware limitations.
2. In the time profiling phase the profiled task priority must be set to the maximum system priority to remove interference from other tasks.
3. The deadline watchdogs priorities are set to the maximum priority - 1. This is because we must ensure that the watchdog tasks are actually executed immediately after release to have the expected behaviour. Running them at the same priority level should not pose a problem, since they immediately relinquish control after starting, thus the jitter in the case of simultaneous release is negligible.