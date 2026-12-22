# Q06 | Deleted API log on EBS and LVM

Q06. A log volume shows 98% used in df but du accounts for only half. A large log was deleted while the API was running. How would you distinguish open deleted files from inode exhaustion, recover safely and prevent recurrence?

Compare hard and symbolic links and describe expansion if necessary.

**22 December 2026 | 7/10 | 65% subjective acceptance**

Credit for open descriptors, lsof, link semantics and conditional restart. Deductions of 0.5 for filesystem accounting, 0.75 for assuming reload works and missing verification, 0.5 for defaulting to migration, 0.75 for missing prevention and 0.5 for incomplete LVM expansion. No deduction for the incomplete ENOSPC evidence in the prompt.

Linux-heavy SRE lens 6/10, excluded from averages. Greater weight on proving reclamation and executing storage expansion. These are coaching lenses, not employer scoring rules.

## Interview answer

At 20% inode use, investigate blocks first. df reports filesystem accounting. du counts allocated space reachable via directory entries. After the final hard link is removed, an open descriptor keeps the file and its blocks alive. A symbolic link has its own inode and stores a path. It can dangle without retaining the target.

```bash
df -hT /var/log
df -i /var/log
sudo du -xsh /var/log
sudo lsof +aL1 /var/log
```

Match the writer PID, deleted file and approximate size to the 49 GiB gap. With 2 GiB still available, verify the actual failing path, write size and failure-time capacity before attributing ENOSPC.

```mermaid
flowchart TD
 A["49 GiB gap"]:::start --> B["Confirm deleted log and writer"]:::inspect
 B --> C["Preserve required logs and reopen safely"]:::action
 C --> D["Verify free blocks and fresh log entries"]:::success
 classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
 classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
 classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
 classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
```

Use the documented log-reopen action. If unsupported, drain and restart one replica at a time with healthy capacity. Repeat lsof and df, confirm writes and API health. Configure rotation, retention, writer reopening and block/inode alerts.

If inodes are exhausted, use GNU du --inodes -x -d 1 /var/log to locate high file counts. Stop runaway creation and expire approved files. Choose filesystems from measured needs.

For genuine expansion, back up first. Verify device mapping with lsblk -f, pvs, vgs and lvs. Confirm EBS growth, grow a partition only if it backs the PV, then pvresize the verified PV. Check free extents, extend the LV and grow the filesystem using lvextend -r where supported. Otherwise grow XFS with xfs_growfs on the mount or ext4 with resize2fs on the LV. Verify lvs, df and application writes.

[Linux unlink](https://man7.org/linux/man-pages/man2/unlink.2.html) | [AWS EBS](https://docs.aws.amazon.com/ebs/latest/userguide/recognize-expanded-volume-linux.html)
