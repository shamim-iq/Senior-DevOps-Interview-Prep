# Q01 | Orders fails after reboot

Q01. After an EC2 reboot, SSH works but the orders service failed at startup. Its journal shows that /data/orders was missing. Ten minutes later the files are visible and a manual service restart succeeds. How would you establish what happened during boot, protect the data, and verify a permanent fix before rebooting the rest of the fleet?

A teammate suggests sleeping for 120 seconds. Explain boot and assess that proposal.

## 21 December 2026 | 7/10 | 65% subjective answer acceptance

Correct late-mount hypothesis, rejection of a fixed delay, final mount dependency, staging and rollback. Deduct 1.5 for the empty-directory workaround, 0.75 for missing boot timing and mount identity evidence, 0.5 for the initramfs handoff and 0.25 for missing reboot failure tests.

## Interview answer

Firmware checks hardware and selects a boot path. GRUB typically loads the kernel and initramfs. The kernel initializes hardware and unpacks initramfs. Early userspace locates and mounts the real root, then hands over to host systemd (PID 1). Services and mounts may start in parallel.

I would keep the instance out of traffic. A late mount is plausible. If the application writes to a placeholder on the root disk, mounting the volume hides those writes. Preserve and reconcile any such data before resuming writes.

Assume /data is the mount and orders a subdirectory. Use the actual mount unit if different.

```bash
findmnt -T /data/orders -o TARGET,SOURCE,FSTYPE,UUID
sudo journalctl -b -o short-monotonic -u data.mount -u orders.service
systemctl cat orders.service
```

Compare the current filesystem with /etc/fstab or the native mount unit. Compare mount completion with application failure during the affected boot. If the mount came first, investigate directory creation and service-user permissions instead.

```mermaid
flowchart TD
 A["Check boot timeline"]:::start --> B{"Correct storage ready?"}:::decision
 B -->|No| C["Block writes and fix mount ordering"]:::action
 B -->|Yes| D["Verify files and permissions"]:::inspect
 C --> E["Reboot canary and verify data"]:::success
 D --> E
 classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
 classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
 classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
 classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
 classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
```

With the correct persistent mount defined, add a service drop-in via systemctl edit orders.service. The second directive guards against a missing mount definition. Use the actual mount point there.

```ini
[Unit]
RequiresMountsFor=/data/orders
ConditionPathIsMountPoint=/data
```

The dependency orders required mounts before startup. The condition skips startup if /data is not mounted. Neither proves the right volume or files are present. Verify expected data before accepting traffic. Test delayed and absent storage in staging. Reboot a drained canary, confirm automatic startup and an expected order read, then shift traffic gradually. Retain rollback and avoid competing writers.

[Boot sequence](https://www.freedesktop.org/software/systemd/man/latest/bootup.html) | [Unit directives](https://man7.org/linux/man-pages/man5/systemd.unit.5.html)
