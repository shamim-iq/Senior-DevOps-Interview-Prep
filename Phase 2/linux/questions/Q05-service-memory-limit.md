# Q05 | Payment API restarts and 502s

Q05. A systemd API restarts under peak traffic. The host has little free RAM but substantial available memory. A teammate suggests dropping caches. How would you distinguish a service memory limit, host OOM and an unrelated crash, recover and verify?

**22 December 2026 | 7/10 | 65% subjective answer acceptance**

Credit for host versus service headroom, reclaimable cache, logs, systemctl edit and rejecting blind host changes. Deduct 0.75 for swap interpretation, 0.75 for describing the OOM killer as a status code, 1 for assuming the restart cause and 0.5 for missing verification.

## Interview answer

The host has 350 MiB unused and an estimated 7.1 GiB available without swapping. Some cache can be reclaimed. The 1.2 GiB of occupied swap shows stored pages. Zero si/so shows no observed swap traffic in the sampled intervals. Swappiness changes reclaim preferences, never swap capacity.

The service group uses 1.9 GiB against a 2 GiB ceiling. This makes local pressure plausible. If reclaim fails, the kernel can kill a process in the constrained group to release memory. An earlier host OOM or application crash remains possible.

```bash
sudo journalctl -u payment-api.service -n 100
sudo journalctl -k -b | grep -Ei 'oom|out of memory|killed process'
systemctl show payment-api.service -p MemoryCurrent -p MemoryMax -p NRestarts -p Restart
```

Match timestamps, PID and cgroup to the failure. Check kernel scope and unit exit reason. SIGKILL alone cannot establish OOM. Current usage after restart cannot reconstruct the peak.

```mermaid
flowchart TD
 A["502 and restart"]:::start --> B{"Service OOM confirmed?"}:::decision
 B -->|Yes| C["Measure peak and check for leaks"]:::action
 B -->|No| D["Check host pressure and app exit"]:::inspect
 C --> E["Verify under peak traffic"]:::success
 D --> E
 classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
 classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
 classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
 classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
 classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
```

Shift traffic to healthy capacity. Roll back a leaking release or tune concurrency. For legitimate peaks with host headroom, test a measured MemoryMax increase via systemctl edit on a canary. Docker alone cannot correct memory growth. Check no new OOM kills or restarts, stable memory, normal p95 and 502 rate under comparable traffic.

[Kernel memory controls](https://docs.kernel.org/admin-guide/cgroup-v2.html) | [Swappiness](https://docs.kernel.org/admin-guide/sysctl/vm.html)
