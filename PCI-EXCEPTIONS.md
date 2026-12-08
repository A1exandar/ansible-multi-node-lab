# PCI-DSS exceptions

Profile: `xccdf_org.ssgproject.content_profile_pci-dss` (PCI-DSS v4.0.1; RHEL 10 and AlmaLinux 9 datastreams), scanned with OpenSCAP.
Every rule listed here fails on purpose. Each exception names the risk it accepts and the controls that reduce it.

| Rule | Hosts | Reason | Compensating controls |
|---|---|---|---|
| `sudo_require_authentication` | all | The `ansible` service account runs unattended automation and needs sudo without a password prompt (`/etc/sudoers.d/ansible`, NOPASSWD). | Password locked (`passwd -l`); SSH login with a key only; `AllowUsers` limits who can log in over SSH; root cannot log in over SSH; auditd records every action with `auid=ansible`; sudo runs with `use_pty` and logs to `/var/log/sudo.log`. |
| `bios_enable_execution_restrictions` | server1, server2, idm1 (the AlmaLinux 9 profile has no such rule) | NX/XD is a firmware setting of the hypervisor (VMware Fusion), not of the guest OS. | The kernel enables NX by default on aarch64; checked by the virtualization host, not by Ansible. |
| `network_nmcli_permissions` | server1, server2, idm1 (RHEL 10 only; mon1 passes with the `.pkla` file) | The check looks for a `.pkla` file from `polkit-pkla-compat`, which does not exist in RHEL 10 (polkit reads only JavaScript rules). | The same control is in `/etc/polkit-1/rules.d/10-nm-harden-access.rules`: every NetworkManager action by a non-root user needs admin authentication. |
| `aide_periodic_cron_checking` | server1, server2, mon1, idm1 | The check accepts only a cron entry (`<time> root /usr/sbin/aide --check` in crontab or cron.d). The daily check runs from a systemd timer instead, which the check cannot see. | `aidecheck.timer` (daily 04:05, `RandomizedDelaySec=30min`, `Persistent=true`, so a check missed while the host was off runs after boot) starts `aidecheck.service` (`Nice=19`, idle I/O). Results go to the journal; a check that finds changes leaves the unit `failed`, which monitoring can alert on. Verify: `systemctl list-timers aidecheck.timer`. |
| `no_files_unowned_by_user`, `file_permissions_ungroupowned` | server2, mon1 (any node where an IdM user has logged in) | The check builds its list of valid owners from the local `/etc/passwd` and `/etc/group` only. IdM (FreeIPA) users such as `marko` (UID/GID 34000004) are not local, so their home directories under `/home` are seen as unowned. | The files are owned by valid centralized identities, resolvable through SSSD (`getent passwd marko`). `find /` for `-nouser -o -nogroup`, which honors nsswitch (`sss`), reports zero truly orphaned files. HBAC limits who can log in and have a home created. |

Planned: replace the NOPASSWD exception with a sudo password stored in Ansible Vault.

Last review: 2026-12-08
