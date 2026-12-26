# Linux feedback

[Progress](Progress.md)


## 21 December 2026 | [Q01](questions/Q01-boot-mount-order.md) | 7/10 | 65% subjective estimate

Correct late-mount hypothesis, rejection of a fixed delay, final mount dependency, staging and rollback. Deduct 1.5 for the empty-directory workaround, 0.75 for missing boot timing and mount identity evidence, 0.5 for the initramfs handoff and 0.25 for missing reboot failure tests. Retest safe behavior with unavailable storage.

## 21 December 2026 | [Q02](questions/Q02-ssh-key-rejection.md) | 6/10 | 55% subjective estimate

Credit for rejecting root/password access, preserving the admin session, checking logs and suspecting authorized_keys. Deductions cover treating a stopped service as the leading cause (1.5), missing client key and hardening policy checks (1), unspecified ownership and modes (1), and missing a fresh login test (0.5). Groups, sudo scope and path traversal still need assessment.

## 21 December 2026 | [Q03](questions/Q03-payment-worker.md) | 6.5/10 | 60% subjective estimate

Credit for PID/PPID, all three state names, zombie exit status, delayed kill in D, signal intent, niceness direction and rejecting blind restart. Deduct 1 for claiming SIGKILL removes zombies, 0.5 for inferring shortages from S, 0.5 for missing targeted wait evidence and 1.5 for missing duplicate-safe recovery and verification. No separate syntax deduction.

## 21 December 2026 | [Q04](questions/Q04-load-ebs-nfs.md) | 6/10 | 55% subjective estimate

Credit for the three windows, recognizing I/O waits, rejecting CPU scaling and renice, naming iostat and checking application latency. Deduct 1 for CPU-only load and counting tasks with wa, 1.5 for missing NFS evidence and incomplete device diagnosis, 1 for proposing cleanup without capacity evidence and 0.5 for incomplete recovery checks. No syntax penalty.

## 22 December 2026 | [Q05](questions/Q05-service-memory-limit.md) | 7/10 | 65% subjective estimate

Credit for host versus service headroom, reclaimable cache, logs, systemctl edit and rejecting blind host changes. Deduct 0.75 for swap interpretation, 0.75 for describing the OOM killer as a status code, 1 for assuming the restart cause and 0.5 for missing verification. Retest failure-time evidence.

## 22 December 2026 | [Q06](questions/Q06-deleted-logs.md) | 7/10 | 65% subjective estimate

Credit for open descriptors, lsof, link semantics and conditional restart. Deductions of 0.5 for filesystem accounting, 0.75 for assuming reload works and missing verification, 0.5 for defaulting to migration, 0.75 for missing prevention and 0.5 for incomplete LVM expansion. No deduction for the incomplete ENOSPC evidence in the prompt. Linux-heavy SRE coaching score 6/10 excluded from average.

## 23 December 2026 | [Q07](questions/Q07-private-api-timeout.md) | 6.5/10 | 60% subjective estimate

Credit for DNS, loopback versus wildcard binding, client egress, stateful security groups and certificate validity. Deduct 1 for missing listener and TCP evidence, 1 for broad firewall scope and missing return-path checks, 1 for using ping as HTTP verification and 0.5 for the cache detour and imprecise refusal diagnosis. Verification remains open.

## 27 December 2026 | [Q08](questions/Q08-cron-backup.md) | 6.5/10 | 60% subjective estimate

Correctly identified gzip masking a failed dump, the purpose of $?, cron ownership, journal inspection and least privilege. Deduct 0.75 for missing identity and environment checks, 1 for incomplete exit semantics and failure handling, 0.75 for missing rotation diagnosis and 1 for missing restore proof. No bonus penalty.

## Linux review

Eight first attempts total 52.5/80, averaging 6.56/10. Mean subjective answer estimate 60.63%. All eight scenarios attempted, three of eight essential checks fully covered. No independent retests yet.

Ready for a general DevOps screening with practice still needed for Linux incident rounds. Strongest areas were mount ordering, service memory limits and deleted open files. Least privilege recurred in Q02 and Q08. The largest gap is proving recovery, from fresh SSH login and duplicate-safe payment processing to remote HTTP and database restores. Prioritize those tests, then revisit blocked tasks versus CPU wait, OOM evidence, process limits, LVM and rotation. Q08 identified a misleading success signal but did not demonstrate recovery.
