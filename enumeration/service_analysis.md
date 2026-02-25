# Service Analysis

## Identified Services

| Port | Service | Version |
|------|----------|----------|
| 22 | OpenSSH | 2.9p2 |
| 80 | Apache | 1.3.20 |
| 111 | rpcbind | v2 |
| 139 | Samba | smbd |
| 443 | Apache SSL | OpenSSL/0.9.6b |

---

## Attack Surface Evaluation

### SSH (22)
- Version is outdated.
- No credentials available.
- Not immediately exploitable.

### Apache (80/443)
- Legacy version.
- No obvious web vulnerabilities discovered during initial testing.

### Samba (139)
- High-priority target.
- Version identified: 2.2.1a
- Known history of critical vulnerabilities.

---

## Conclusion

SMB service selected as primary attack vector due to:
- Outdated version
- Known remote code execution exploits
- High impact if compromised

Next step: Exploit research.
