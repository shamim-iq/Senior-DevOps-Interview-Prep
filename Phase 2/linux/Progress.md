# Linux revision

[Phase 2 calendar](../README.md) | [Feedback](Feedback.md) | [Answers](questions/)

2026-12-18 through 2026-12-19 IST

3 assessed | Average 6.5/10 | Subjective acceptance estimate 60% | Recovery verification needs retesting

## Minimum coverage (3/8)

- [x] ✅ 2026-12-18 | [Q01](questions/Q01-boot-mount-order.md) | Boot, mounts and systemd
- [x] ✅ 2026-12-18 | [Q02](questions/Q02-ssh-key-rejection.md) | Users, permissions and SSH
- [x] ✅ 2026-12-18 | [Q03](questions/Q03-payment-worker.md) | Processes, signals and scheduling
- [ ] 2026-12-18 | Q04 | CPU load and I/O waits
- [ ] 2026-12-19 | Q05 | Memory pressure and OOM
- [ ] 2026-12-19 | Q06 | Disk usage, inodes and open files
- [ ] 2026-12-19 | Q07 | DNS, sockets and firewall
- [ ] 2026-12-19 | Q08 | Cron, logs and rotation

## Interview plan for 19 December

Q01 through Q04 carried over from 18 December. Budget 25 minutes per scenario including feedback, two 10-minute breaks, 40 minutes for follow-ups and 20 minutes for the final review. Total 4 hours 40 minutes. Check remaining availability after Q04 and flag any overrun before changing dates.

Ask one incident at a time. Use short command outputs to test interpretation. Score the diagnosis, supporting evidence, safe mitigation and proof of recovery. Keep shell work practical. Use Phase 2 evidence alone. At the end report averages, unchecked items, retest results and readiness.

## Essential checks (1/8)

Assess within scheduled scenarios or add a focused follow-up. Link each demonstrated aspect to its answer.

- [x] ✅ [Q01](questions/Q01-boot-mount-order.md) | Reboot failure, boot stages, persistent mounts, filesystem identity and service ordering
- [ ] Q02 | SSH key rejection, ownership, directory traversal, groups, sudo and access recovery
- [ ] Q03 | Stuck worker, process states, parent and child processes, signals, priority and limits
- [ ] Q04 | High latency with spare CPU, load per core, blocked tasks, disk and network storage
- [ ] Q05 | Unexpected restarts, cache, available memory, swap and host versus cgroup OOM
- [ ] Q06 | Failed writes, blocks, inodes, deleted open files, links, LVM and safe file operations
- [ ] Q07 | Local success and remote failure, DNS, routing, TCP listeners, firewall, TLS and HTTP
- [ ] Q08 | Scheduled backup failure, cron environment, timers, shell pipelines, exit codes, logs and rotation

## Pending

Q04. An eight-vCPU instance has a load average of 24, 70% CPU idle and rising request latency. How would you distinguish CPU contention from local disk or network storage waits and verify recovery?

## Attempts

| Date | Evidence | Score | Estimate | Recovery |
|---|---|---|---|---|
| 2026-12-21 | [Q01](questions/Q01-boot-mount-order.md) | 7/10 | 65% | First attempt |
| 2026-12-21 | [Q02](questions/Q02-ssh-key-rejection.md) | 6/10 | 55% | First attempt |
| 2026-12-21 | [Q03](questions/Q03-payment-worker.md) | 6.5/10 | 60% | First attempt |

## Revision

- [ ] Retest identified gaps independently
- [ ] Review readiness and remaining gaps at the deadline
- [ ] Q01 | Verify filesystem identity, boot ordering and safe behavior when storage is absent.
- [ ] Q02 | Interpret key rejection, check group policy and modes, verify independent login.
- [ ] Q03 | Retest zombie handling and safe payment recovery. Process limits remain unassessed.
