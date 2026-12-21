# Linux feedback

[Progress](Progress.md)


## 21 December 2026 | [Q01](questions/Q01-boot-mount-order.md) | 7/10 | 65% subjective estimate

Correct late-mount hypothesis, rejection of a fixed delay, final mount dependency, staging and rollback. Deduct 1.5 for the empty-directory workaround, 0.75 for missing boot timing and mount identity evidence, 0.5 for the initramfs handoff and 0.25 for missing reboot failure tests. Retest safe behavior with unavailable storage.

## 21 December 2026 | [Q02](questions/Q02-ssh-key-rejection.md) | 6/10 | 55% subjective estimate

Credit for rejecting root/password access, preserving the admin session, checking logs and suspecting authorized_keys. Deductions cover treating a stopped service as the leading cause (1.5), missing client key and hardening policy checks (1), unspecified ownership and modes (1), and missing a fresh login test (0.5). Groups, sudo scope and path traversal still need assessment.
