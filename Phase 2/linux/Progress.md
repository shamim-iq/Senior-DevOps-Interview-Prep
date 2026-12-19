# Linux revision

[Phase 2 calendar](../README.md) | [Feedback](Feedback.md) | [Answers](questions/)

2026-12-18 through 2026-12-19 IST

0 assessed | Average N/A | Acceptance estimate N/A | Readiness N/A

## Minimum coverage (0/8)

- [ ] 2026-12-18 | Q01 | Boot, mounts and systemd
- [ ] 2026-12-18 | Q02 | Users, permissions and SSH
- [ ] 2026-12-18 | Q03 | Processes, signals and scheduling
- [ ] 2026-12-18 | Q04 | CPU load and I/O waits
- [ ] 2026-12-19 | Q05 | Memory pressure and OOM
- [ ] 2026-12-19 | Q06 | Disk usage, inodes and open files
- [ ] 2026-12-19 | Q07 | DNS, sockets and firewall
- [ ] 2026-12-19 | Q08 | Cron, logs and rotation

## Interview plan for 19 December

Q01 through Q04 carried over from 18 December. Budget 25 minutes per scenario including feedback, two 10-minute breaks, 40 minutes for follow-ups and 20 minutes for the final review. Total 4 hours 40 minutes. Check remaining availability after Q04 and flag any overrun before changing dates.

Ask one incident at a time. Use short command outputs to test interpretation. Score the diagnosis, supporting evidence, safe mitigation and proof of recovery. Keep shell work practical. Use Phase 2 evidence alone. At the end report averages, unchecked items, retest results and readiness.

## Essential checks (0/8)

Assess within scheduled scenarios or add a focused follow-up. Link each demonstrated aspect to its answer.

- [ ] Q01 | Reboot failure, boot stages, persistent mounts, filesystem identity and service ordering
- [ ] Q02 | SSH key rejection, ownership, directory traversal, groups, sudo and access recovery
- [ ] Q03 | Stuck worker, process states, parent and child processes, signals, priority and limits
- [ ] Q04 | High latency with spare CPU, load per core, blocked tasks, disk and network storage
- [ ] Q05 | Unexpected restarts, cache, available memory, swap and host versus cgroup OOM
- [ ] Q06 | Failed writes, blocks, inodes, deleted open files, links, LVM and safe file operations
- [ ] Q07 | Local success and remote failure, DNS, routing, TCP listeners, firewall, TLS and HTTP
- [ ] Q08 | Scheduled backup failure, cron environment, timers, shell pipelines, exit codes, logs and rotation

## Pending

Q01. After an EC2 reboot, SSH works but the orders service failed at startup. Its journal shows that /data/orders was missing. Ten minutes later the files are visible and a manual service restart succeeds. How would you establish what happened during boot, protect the data, and verify a permanent fix before rebooting the rest of the fleet?

## Attempts

| Date | Evidence | Score | Estimate | Recovery |
|---|---|---|---|---|

## Revision

- [ ] Retest identified gaps independently
- [ ] Review readiness and remaining gaps at the deadline
