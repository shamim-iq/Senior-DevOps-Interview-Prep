# Linux revision

[Phase 2 calendar](../README.md) | [Feedback](Feedback.md) | [Answers](questions/)

2026-12-18 through 2026-12-19 IST

8 assessed | Average 6.56/10 | Mean subjective answer estimate 60.63% | Recovery verification needs retesting

## Minimum coverage (8/8)

- [x] ✅ 2026-12-18 | [Q01](questions/Q01-boot-mount-order.md) | Boot, mounts and systemd
- [x] ✅ 2026-12-18 | [Q02](questions/Q02-ssh-key-rejection.md) | Users, permissions and SSH
- [x] ✅ 2026-12-18 | [Q03](questions/Q03-payment-worker.md) | Processes, signals and scheduling
- [x] ✅ 2026-12-18 | [Q04](questions/Q04-load-ebs-nfs.md) | CPU load and I/O waits
- [x] ✅ 2026-12-19 | [Q05](questions/Q05-service-memory-limit.md) | Memory pressure and OOM
- [x] ✅ 2026-12-19 | [Q06](questions/Q06-deleted-logs.md) | Disk usage, inodes and open files
- [x] ✅ 2026-12-19 | [Q07](questions/Q07-private-api-timeout.md) | DNS, sockets and firewall
- [x] ✅ 2026-12-19 | [Q08](questions/Q08-cron-backup.md) | Cron, logs and rotation

## Interview plan for 19 December

Q01 through Q04 carried over from 18 December. Budget 25 minutes per scenario including feedback, two 10-minute breaks, 40 minutes for follow-ups and 20 minutes for the final review. Total 4 hours 40 minutes. Check remaining availability after Q04 and flag any overrun before changing dates.

Ask one incident at a time. Use short command outputs to test interpretation. Score the diagnosis, supporting evidence, safe mitigation and proof of recovery. Keep shell work practical. Use Phase 2 evidence alone. At the end report averages, unchecked items, retest results and readiness.

## Essential checks (3/8)

Assess within scheduled scenarios or add a focused follow-up. Link each demonstrated aspect to its answer.

- [x] ✅ [Q01](questions/Q01-boot-mount-order.md) | Reboot failure, boot stages, persistent mounts, filesystem identity and service ordering
- [ ] Q02 | SSH key rejection, ownership, directory traversal, groups, sudo and access recovery
- [ ] Q03 | Stuck worker, process states, parent and child processes, signals, priority and limits
- [ ] Q04 | High latency with spare CPU, load per core, blocked tasks, disk and network storage
- [x] ✅ [Q05](questions/Q05-service-memory-limit.md) | Unexpected restarts, cache, available memory, swap and host versus cgroup OOM
- [ ] Q06 | Failed writes, blocks, inodes, deleted open files, links, LVM and safe file operations
- [x] ✅ [Q07](questions/Q07-private-api-timeout.md) | Local success and remote failure, DNS, routing, TCP listeners, firewall, TLS and HTTP
- [ ] [Q08](questions/Q08-cron-backup.md) | Scheduled backup failure, cron environment, timers, shell pipelines, exit codes, logs and rotation

## Pending

Eight scenarios assessed. [Consolidated review](Feedback.md#linux-review) completed 27 December. Five essential checks remain partial. Continue with [Azure Q01](../azure/Progress.md#pending).

## Attempts

| Date | Evidence | Score | Estimate | Recovery |
|---|---|---|---|---|
| 2026-12-21 | [Q01](questions/Q01-boot-mount-order.md) | 7/10 | 65% | First attempt |
| 2026-12-21 | [Q02](questions/Q02-ssh-key-rejection.md) | 6/10 | 55% | First attempt |
| 2026-12-21 | [Q03](questions/Q03-payment-worker.md) | 6.5/10 | 60% | First attempt |
| 2026-12-21 | [Q04](questions/Q04-load-ebs-nfs.md) | 6/10 | 55% | First attempt |
|   2026-12-22 | [Q05](questions/Q05-service-memory-limit.md) | 7/10 | 65% | First attempt |
| 2026-12-22 | [Q06](questions/Q06-deleted-logs.md) | 7/10 | 65% | First attempt |
| 2026-12-23 | [Q07](questions/Q07-private-api-timeout.md) | 6.5/10 | 60% | First attempt |
| 2026-12-27 | [Q08](questions/Q08-cron-backup.md) | 6.5/10 | 60% | First attempt |

## Revision

- [ ] Retest identified gaps independently
- [x] ✅ [Readiness review](Feedback.md#linux-review) completed 27 December, eight days late
- [ ] Q01 | Verify filesystem identity, boot ordering and safe behavior when storage is absent.
- [ ] Q02 | Interpret key rejection, check group policy and modes, verify independent login.
- [ ] Q03 | Retest zombie handling and safe payment recovery. Process limits remain unassessed.
- [ ] Q04 | Retest load, b versus wa and EBS versus NFS under comparable traffic.
- [ ] Q05 | Retest swap activity, OOM scope and peak-load verification.
- [ ] Q06 | Retest LVM expansion, log reopening and capacity verification.
- [ ] Q07 | Retest scoped rules, TCP evidence and remote HTTP validation.
- [ ] Q08 | Retest cron identity and environment, pipeline failure propagation, rotation and a test restore. Timers unassessed.
