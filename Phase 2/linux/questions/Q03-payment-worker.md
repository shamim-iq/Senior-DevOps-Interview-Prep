# Q03 | Stalled payment worker

Q03. A worker managed by systemd stops processing jobs. Its parent shows S, one child shows D and another Z. A teammate suggests killing all three and starting a second worker. How would you diagnose the states and recover without duplicate processing?

**21 December 2026 | 6.5/10 | 60% subjective answer acceptance**

Credit for PID/PPID, all three state names, zombie exit status, delayed kill in D, signal intent, niceness direction and rejecting blind restart. Deduct 1 for claiming SIGKILL removes zombies, 0.5 for inferring shortages from S, 0.5 for missing targeted wait evidence and 1.5 for missing duplicate-safe recovery and verification.

## Interview answer

I would pause new claims and preserve in-flight payment IDs. An active service can be stalled. PID identifies a process and PPID its current parent. One snapshot cannot establish the root cause.

| PID | Interpretation |
|---|---|
| 2100 S | Interruptible wait, possibly for a child or queue event. Usually killable. |
| 2101 D | Kernel wait, often I/O. SIGKILL may remain pending until the wait ends. |
| 2102 Z | Already exited. Its parent must collect its status with wait or waitpid. Signals cannot reap it. |

An orphan has lost its original parent and is reparented to a subreaper or PID 1. It can be sleeping. A zombie can also be adopted and reaped. Investigate persistent zombie accumulation in the parent.

```bash
ps -o pid,ppid,stat,wchan:30,etime,cmd -p 2100,2101,2102
sudo journalctl -u payment-worker.service -n 100
sudo journalctl -k -b -n 100
vmstat 1
```

Repeat the snapshot to check persistence. Correlate the wait channel with worker logs, kernel storage or NFS errors and blocked tasks. Use the actual unit name. systemctl status 2100 can identify the owning unit. For PID logs use journalctl -b _PID=2100.

```mermaid
flowchart TD
 A["Pause claims and save IDs"]:::start --> B["Investigate blocked I/O"]:::inspect
 B --> C["Ensure old worker cannot submit"]:::action
 C --> D["Reconcile payments and verify one charge per ID"]:::success
 classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
 classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
 classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
 classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
```

SIGTERM requests termination and permits cleanup if handled. SIGKILL cannot be caught. Lower nice values favor runnable tasks under CPU contention and cannot resolve blocked I/O.

Resolve the dependency and coordinate graceful shutdown if needed. Before replacement, verify the old worker and children have exited or lost authority to submit. Compare provider records with the ledger. Record confirmed successes, hold ambiguous payments and retry confirmed unprocessed work with the original idempotency key where supported. Resume one worker and verify queue age falls and each successful order has exactly one charge.

[Process states](https://man7.org/linux/man-pages/man1/ps.1.html) | [Child status](https://man7.org/linux/man-pages/man2/wait.2.html)
