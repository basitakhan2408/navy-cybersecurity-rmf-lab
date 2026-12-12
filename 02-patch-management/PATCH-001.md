# PATCH-001: Linux Security Patch Management

## 1. Objective

Identify, assess, remediate, and validate software vulnerabilities while maintaining system availability, security, and operational integrity within a simulated DoD cybersecurity environment.

## 2. System Information

- Operating System: Debian 13 (Trixie)
- Architecture: x86_64
- Environment: Chromebook Linux Container
- Assessment Date: December 12, 2026
- Affected Package: curl

## 3. Vulnerability Identification

Commands executed:

```bash
sudo apt update
apt list --upgradable
apt changelog curl
```

Identified CVEs from the package changelog:

- CVE-2026-92392
- CVE-2026-8286
- CVE-2026-8924
- CVE-2026-8927

Independent vendor advisory verification remains pending.

## 4. Patch Applicability Assessment

- Installed Version: 8.14.1-2+deb13u5
- Target Version: 8.14.1-2+deb13u7
- Repository: deb.debian.org

Verified package information:

```bash
apt policy curl
```

Performed dependency and impact analysis:

```bash
sudo apt -s install --only-upgrade curl
```

Results:

- Packages to upgrade: 3
- Packages to install: 0
- Packages to remove: 0
- Dependency conflicts reported: 0

## 5. Pre-Patch Validation

Established a system functionality baseline using:

```bash
dpkg -l curl
curl --version
curl -I https://www.google.com
systemctl --failed
```

Results:

- Installed package verified
- Curl executable operational
- HTTPS connectivity successful
- HTTP/2 200 response received
- Zero failed systemd units

## 6. Backup and Recovery

Completed a backup of the Linux container using the ChromeOS Linux backup utility before implementing system changes.

Recovery strategy: Restore the Linux environment from backup if necessary.

Backup restoration was not tested.

## 7. Patch Implementation

Executed:

```bash
sudo apt install --only-upgrade curl
```

Targeted packages:

- curl
- libcurl4t64
- libcurl3t64-gnutls

## 8. Post-Patch Validation

| Assessment | Before Patch | After Patch |
|---|---|---|
| Package revision | deb13u5 | deb13u7 |
| Curl functionality | Passed | Passed |
| HTTPS connectivity | HTTP/2 200 | HTTP/2 200 |
| Failed systemd units | 0 | 0 |
| Target update outstanding | Yes | No |

All five post-patch validation checks passed. No regression was observed in the tested functionality.

## 9. RHEL Equivalent Commands

| Task | RHEL 8/9 Command |
|---|---|
| Check updates | dnf check-update |
| Identify CVEs | dnf updateinfo list --cves |
| Review security advisories | dnf updateinfo info security |
| Verify installed package | rpm -q curl |
| Simulate patch installation | dnf upgrade curl --assumeno |
| Install patch | dnf upgrade curl |
| Check failed services | systemctl --failed |

RHEL commands are provided for reference and were not executed during this exercise.

## 10. NIST SP 800-53 Control Mapping

| Control | Description |
|---|---|
| SI-2 | Flaw Remediation |
| RA-5 | Vulnerability Monitoring and Scanning |
| CM-3 | Configuration Change Control |
| CM-4 | Impact Analyses |
| CP-9 | System Backup |
| CP-10 | System Recovery and Reconstitution |

## 11. Remediation Status

- Patch Deployment: Completed
- Functional Validation: Passed
- Independent CVE Verification: Pending
- Formal Finding Closure: Pending

## 12. Conclusion

Successfully performed a controlled security patch management lifecycle, including vulnerability identification, dependency analysis, backup preparation, patch deployment, and post-patch validation.

## Disclaimer

This is an independent educational cybersecurity lab. No actual Navy systems, government information, or classified material were used. NIST control mappings are illustrative and do not represent formal compliance certification.
