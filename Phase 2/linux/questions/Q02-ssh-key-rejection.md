# Q02 | SSH key rejection after hardening

Q02. After a hardening rollout, an engineer gets Permission denied (publickey) on one EC2 instance. Another administrator still has an open session. How would you diagnose and restore access safely without enabling root passwords?

Ubuntu user ubuntu, port 22 reachable, previously working production.pem. Explain the checks, permissions and validation.

**21 December 2026 | 6/10 | 55% subjective answer acceptance**

Credit for rejecting root/password access, preserving the admin session, checking logs and suspecting authorized_keys. Deductions cover treating a stopped service as the leading cause (1.5), missing client key and hardening policy checks (1), unspecified ownership and modes (1), and missing a fresh login test (0.5).

## Interview answer

The SSH endpoint responded during authentication. Keep the administrator connected. Compare a fresh client attempt with server logs before changing anything.

```bash
# Client: confirm the intended identity is offered
ssh -vvv -o IdentitiesOnly=yes -i production.pem ubuntu@10.0.2.15
# Ubuntu admin: watch the retry and inspect path ownership and modes
sudo journalctl -fu ssh.service
sudo namei -l /home/ubuntu/.ssh/authorized_keys
```

Compare the offered fingerprint with authorized keys. Review hardening changes in /etc/ssh/sshd_config and sshd_config.d, including Match rules, Allowed groups (AllowGroups), PubkeyAuthentication and AuthorizedKeysFile. Check group membership with id ubuntu if restricted.

```mermaid
flowchart TD
 A["SSH rejects login"]:::start --> B{"Expected key offered?"}:::decision
 B -->|No| C["Check client identity and key access"]:::action
 B -->|Yes| D["Compare key, permissions and policy"]:::inspect
 C --> E["Verify fresh login before disconnecting"]:::success
 D --> E
 classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
 classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
 classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
 classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
 classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
```

Conventional user-owned layout. Only correct verified drift. Keep the home directory traversable by its owner and free of group/other write permissions. On Unix clients keep the private key owner-only (600 or 400).

```bash
# State-changing example for confirmed incorrect user-owned paths
sudo chown ubuntu:ubuntu /home/ubuntu/.ssh /home/ubuntu/.ssh/authorized_keys
sudo chmod 700 /home/ubuntu/.ssh
sudo chmod 600 /home/ubuntu/.ssh/authorized_keys
```

File permission fixes take effect on the next login. Only if daemon configuration changed, preserve a rollback copy, run sudo sshd -t and reload ssh.service after validation succeeds. Test a new independent session and verify the intended identity and required privileges before closing the original. Correct the hardening baseline.

[Ubuntu OpenSSH](https://ubuntu.com/server/docs/how-to/security/openssh-server/)
