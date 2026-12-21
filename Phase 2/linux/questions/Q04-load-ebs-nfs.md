# Q04 | High load with idle CPU

Q04. An eight-vCPU instance has a load average of 24, 70% CPU idle and rising request latency. How would you distinguish CPU contention from local disk or network storage waits and verify recovery?

**21 December 2026 | 6/10 | 55% subjective answer acceptance**

Credit for the three windows, recognizing I/O waits, rejecting CPU scaling and renice, naming iostat and checking application latency. Deduct 1 for CPU-only load and counting tasks with wa, 1.5 for missing NFS evidence and incomplete device diagnosis, 1 for proposing cleanup without capacity evidence and 0.5 for incomplete recovery checks.

## Interview answer

Linux load averages include runnable tasks and tasks in uninterruptible sleep. The 1, 5 and 15 minute readings of 24.10, 21.45 and 18.32 suggest rising load. Only 2-3 runnable tasks on 8 vCPUs with roughly 70% idle argue against sustained host CPU saturation. The 21-24 blocked tasks suggest I/O waits. The 12-14% wa measures CPU time accounted as I/O wait. Zero si/so means no observed swap transfers during those samples.

```bash
vmstat 1
ps -eo pid,stat,wchan:28,comm | awk '$2 ~ /^D/'
iostat -xz 1
nfsiostat 1
```

Inspect repeated intervals. The process snapshot gives wait clues. Compare EBS device await and aqu-sz with baseline and volume limits. Compare NFS mount RPC round-trip time, execution time and retransmissions. Correlate with the affected workload and incident window. Neither the mount list nor open file count proves inode exhaustion.

```mermaid
flowchart TD
 A["Many blocked tasks"]:::start --> B["Compare EBS and NFS evidence"]:::inspect
 B --> C["Reduce confirmed contention or restore dependency"]:::action
 C --> D["Verify p95, errors and blocked tasks"]:::success
 classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
 classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
 classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
 classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
```

Throttle competing batch I/O for proven EBS saturation. For NFS, check server and network health and restore the affected path. If neither matches, investigate other kernel waits. Under comparable traffic verify successful requests, normal p95, fewer blocked tasks and recovered storage latency. Load averages can lag.

[vmstat](https://man7.org/linux/man-pages/man8/vmstat.8.html) | [iostat](https://man7.org/linux/man-pages/man1/iostat.1.html) | [nfsiostat](https://man.archlinux.org/man/core/nfs-utils/nfsiostat.8.en)
