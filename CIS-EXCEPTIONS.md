# CIS exceptions (deb1)

Profile: CIS Debian Linux 13 Level 1 Server (ComplianceAsCode v0.1.83, `ssg-debian13-ds.xml`).
Scan: `scap/scan.sh` on deb1. Result: 10 fail, 381 pass. All 10 are listed below.
Last review: 2026-12-02.

| Rule | Why it is not applied | Instead / plan |
|---|---|---|
| `grub2_password`, `grub2_uefi_password` | Lab VM. The console is reachable only through the hypervisor on the admin's workstation. A boot loader password would block unattended reboots. | Access to the hypervisor is the control. Same decision as on the RHEL hosts. |
| `package_systemd-journal-remote_installed`, `systemd_journal_upload_url`, `systemd_journal_upload_server_tls` | Central logging is not built yet. | Phase 3: rsyslog over TLS to mon1. Review then. |
| `journald_disable_forward_to_syslog` | Contradicts `journald_forward_to_syslog`, which passes. Only one of the two can pass. | journald forwards to rsyslog on purpose (rsyslog is the path to central logging). |
| `package_chrony_installed` | CIS needs one time sync daemon; the scanner checks both. | systemd-timesyncd is configured with explicit servers (`service_timesyncd_configured` passes). |
| `aide_periodic_checking_systemd_timer` | The rule expects a unit named `aidecheck.timer`. | Debian's aide package ships `dailyaidecheck.timer` (enabled), which runs the same daily check. |
| `sysctl_net_ipv4_conf_default_rp_filter` | Scanner limitation: the value is set by `/etc/sysctl.d/50-default.conf`, which replaces the vendor file of the same name in `/usr/lib/sysctl.d`. | Runtime value is 1: `cat /proc/sys/net/ipv4/conf/default/rp_filter`. |
| `file_ownerships_var_log` | The check is stricter than its own remediation, which only changes files owned by users with a login shell. `_aide` and `Debian-exim` have nologin and must own their logs to write them. | Owners are service accounts without a shell; group and mode rules pass (`file_groupownerships_var_log`, `permissions_local_var_log`). |
