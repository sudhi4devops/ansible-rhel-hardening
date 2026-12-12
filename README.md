# RHEL Security Hardening — CIS-aligned Ansible Baseline

![ci](https://github.com/sudhi4devops/ansible-rhel-hardening/actions/workflows/ci.yml/badge.svg)
![Ansible](https://img.shields.io/badge/Ansible-production%20profile-EE0000?logo=ansible)
![CIS](https://img.shields.io/badge/CIS-RHEL%208%2F9%20L1-2E7D32)

An Ansible role that applies a **CIS Benchmark Level 1–aligned** security baseline to RHEL 8/9 servers, plus an
**OpenSCAP** playbook that scores the result. Each section is tagged with the CIS chapter it implements, so you can
apply or audit one control area at a time. Tested with **Molecule** on Rocky Linux 8.

## Controls

| Area | Tags | What is enforced |
|---|---|---|
| SSH | `ssh`, `cis_5.2` | No root login, key-only auth, `AllowGroups`, modern ciphers/MACs/KEX only, idle timeout, verbose logging, banner. Config is **validated with `sshd -t` before it is written** |
| Firewall | `firewall`, `cis_3.4` | firewalld running, default zone, only allow-listed services/ports, cockpit and dhcpv6-client removed |
| Auditing | `auditd`, `cis_4.1` | Rules for time changes, identity files, sudoers, logins, kernel modules, SELinux policy; audit config made **immutable** (`-e 2`); logs kept, not rotated away |
| SELinux | `selinux`, `cis_1.6` | Enforcing, targeted policy |
| Kernel | `kernel`, `cis_1.1`, `cis_3.2` | Unused filesystems and USB storage blocked; ICMP redirects, source routing and IP forwarding off; SYN cookies, reverse-path filter, ASLR on; core dumps off |
| Accounts | `accounts`, `cis_5.4`, `cis_5.5` | Password ageing, complexity (`pwquality`), lockout (`faillock`), umask 027, idle shell timeout, `su` limited to wheel, only root has UID 0 |
| Services | `services`, `cis_2` | telnet/tftp/rsh/NIS/xinetd removed; rpcbind, avahi, cups disabled; chrony enabled with time sources from `hardening_ntp_servers` (default `pool.ntp.org`), client-only |
| Banners | `banner`, `cis_1.7` | Legal notice on `/etc/issue`, `/etc/issue.net`, `/etc/motd` |

## Usage

```bash
ansible-galaxy collection install -r requirements.yml

# Preview every change first
ansible-playbook playbooks/harden.yml -l web --check --diff

# Apply
ansible-playbook playbooks/harden.yml -l web

# Just one area
ansible-playbook playbooks/harden.yml --tags ssh

# Measure compliance with OpenSCAP (CIS Server L1 profile); HTML reports land in reports/
ansible-playbook playbooks/compliance-scan.yml
```

Point servers at internal time sources (names containing `pool` use chrony's `pool` directive, others `server`):

```bash
ansible-playbook playbooks/harden.yml --tags services \
  -e '{"hardening_ntp_servers": ["ntp1.corp.example", "ntp2.corp.example"]}'
```

> **Before applying SSH hardening**, make sure your admin account is in `wheel` (or a group listed in
> `hardening_ssh_allow_groups`) and logs in with a key, or you will lock yourself out.

## Design notes

- **Everything is a variable** in `defaults/main.yml` (ports, groups, password policy, sysctl values, packages), so
  each environment can override without editing the role.
- **Container-aware**: kernel parameters, SELinux and firewalld runtime changes are skipped automatically when the
  target is a container, which is what lets the role run under Molecule.
- **Safe changes**: SSH config uses a drop-in validated with `sshd -t`; services restart through handlers only when
  something changed; the playbook is **idempotent** (checked by Molecule).

## Layout

```
roles/rhel_hardening/
  defaults/main.yml       # all tunables
  tasks/{ssh,firewall,auditd,selinux,kernel,accounts,services,banner}.yml
  templates/              # sshd drop-in, audit rules, chrony.conf
playbooks/
  harden.yml              # apply baseline
  compliance-scan.yml     # OpenSCAP CIS scan + report
molecule/default/         # Rocky Linux 8 converge / idempotence / verify
```

## RHEL 8 compatibility

`ansible-core` 2.17 and later can't manage RHEL 8 hosts: they need Python 3.8+ on the managed node, and the `dnf`
module needs the system Python 3.6 bindings. CI therefore pins **ansible-core 2.16** (`requirements-dev.txt`) for
the Rocky Linux 8 Molecule run. Once the fleet is on RHEL 9, newer releases work too.

## License

MIT
