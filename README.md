# Ansible multi-node lab: RHEL security baseline

Four Linux servers (RHEL 10, AlmaLinux 9, Debian 13) hardened against **PCI-DSS v4.0.1** and **CIS Level 1** with Ansible, and verified with OpenSCAP scans before and after. Every change goes through a playbook and Git. Nothing is fixed by hand on a server.

## Results

| Host | OS | Profile | Fail before | Fail after | Remaining |
|---|---|---|---|---|---|
| `server1` | RHEL 10 | PCI-DSS v4.0.1 | 118 | **4** | all documented exceptions |
| `server2` | RHEL 10 | PCI-DSS v4.0.1 | 118 | **4** | all documented exceptions |
| `mon1` | AlmaLinux 9 | PCI-DSS v4.0.1 | 114 | **2** | all documented exceptions |
| `deb1` | Debian 13 | CIS Level 1 Server | 130 | **10** | all documented exceptions |

Each remaining failure is a deliberate decision with the accepted risk and its compensating controls: [PCI-EXCEPTIONS.md](PCI-EXCEPTIONS.md), [CIS-EXCEPTIONS.md](CIS-EXCEPTIONS.md).

## What is hardened

**RHEL and AlmaLinux** (`pci-fixes.yml`, one playbook for both, with conditions per major version)
- **Packages:** GPG checks on every repository, Red Hat key imported.
- **Authentication:**
  - authselect without `nullok`;
  - password quality, history and aging;
  - faillock;
  - `su` limited to a group;
  - shell timeout.
- **SSH:**
  - key-only login, no root;
  - `AllowUsers`;
  - no forwarding;
  - conflicting vendor settings removed.
- **sudo:** `use_pty`, a separate log file, a short timestamp timeout.
- **Audit:**
  - auditd with 92 rules (identity files, sudoers, privileged commands, time, mounts, kernel modules);
  - `audit=1` on the kernel command line;
  - rules immutable (`-e 2`);
  - forwarded to syslog.
- **Integrity:** AIDE database with a daily check from a systemd timer (`Persistent`, randomized delay, low CPU and I/O priority).
- **Crypto:** system-wide crypto policy enforced as `DEFAULT`. `FUTURE` was tested, and its effect proven with rejected SSH algorithms, before it was reverted.
- **Network:**
  - kernel parameters;
  - firewalld with a default `drop` zone and only the required services per host;
  - unused protocols (SCTP) and USB storage blocked;
  - NetworkManager changes need admin authentication (polkit).
- **Other:** core dumps disabled, cron restricted to an allow list, the mail server bound to loopback.

**Debian** (`debian-cis.yml`)
- **Same controls, Debian way:**
  - PAM via `pam-auth-update` profiles (pwquality, faillock, pwhistory);
  - ufw instead of firewalld;
  - AppArmor enabled at boot.
- **Mounts and logging:**
  - `/dev/shm` and `/tmp` mounted `nodev,nosuid,noexec`;
  - journald and rsyslog;
  - permissions on `/var/log`.
- **Accounts and time:** system accounts without a login shell; time sync with systemd-timesyncd.

## How it is verified

- **OpenSCAP scan** before and after every batch of fixes (`oscap xccdf eval`, SCAP Security Guide datastreams). A diff of failed rules is taken between scans.
- **Idempotency:** every playbook runs twice. The second run must report `changed=0`.
- **Dry run:** `--check --diff` before every change. Read-only tasks run in check mode (`check_mode: false`), so the dry run reports real changes only.
- **Drift test:** a setting is changed by hand on purpose (for example, the crypto policy set to `LEGACY`), and the playbook must put it back.
- **Negative tests:**
  - a password login over SSH must be refused without a prompt;
  - a weak SSH algorithm must be rejected;
  - a closed port must show as filtered in `nmap` from another host.

## Nodes

| Host | OS | Role |
|---|---|---|
| `server1` | RHEL 10 | Ansible control node, local package repository |
| `server2` | RHEL 10 | application server |
| `mon1` | AlmaLinux 9 | logging and monitoring |
| `deb1` | Debian 13 | second distribution family |

All nodes are aarch64 VMs on VMware Fusion. Inventory groups: `rhel` (server1, server2, mon1), `debian` (deb1), `monitoring` (mon1).

## Repository

| File | Purpose |
|---|---|
| `pci-fixes.yml` | PCI-DSS baseline for the `rhel` group |
| `debian-cis.yml` | CIS Level 1 baseline for the `debian` group |
| `remove-lab-users.yml` | removes old exercise accounts and everything they own (files, linger, timers) |
| `vmtools.yml` | open-vm-tools on both families (`ansible_os_family`, `ansible.builtin.package`) |
| `PCI-EXCEPTIONS.md`, `CIS-EXCEPTIONS.md` | accepted risks with compensating controls |
| `group_vars/`, `host_vars/` | per-host differences (for example, which services each firewall opens) |
| `collections/requirements.yml` | pinned `community.general` version |

## Usage

    ansible-galaxy collection install -r collections/requirements.yml
    ansible all -m ping -o
    ansible-playbook pci-fixes.yml --check --diff
    ansible-playbook pci-fixes.yml
    ansible-playbook debian-cis.yml

## Next

1. Central logging: rsyslog to `mon1`, persistent journald.
2. Monitoring: Prometheus, node_exporter and Grafana in Podman.
3. Operations: rolling patching (`serial: 1`), database backups with restore tests, internal CA and TLS.
4. Incident simulations, with a short write-up for each (cause, fix, prevention).
5. Centralized identity with FreeIPA and SSSD.
