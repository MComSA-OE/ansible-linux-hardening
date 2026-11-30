# Ansible Linux Hardening

[![Lint](https://github.com/MComSA-OE/ansible-linux-hardening/actions/workflows/lint.yml/badge.svg)](https://github.com/MComSA-OE/ansible-linux-hardening/actions/workflows/lint.yml)
![Ansible](https://img.shields.io/badge/Ansible-core-EE0000?logo=ansible&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04%20%7C%2024.04-E95420?logo=ubuntu&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

An Ansible playbook that turns a fresh Ubuntu server into a **hardened, consistent baseline** with one command.

Every new server should start from the same secure state: key-only SSH, a default-deny firewall, brute-force protection and automatic security updates. Doing that by hand on each server is slow and easy to get wrong. This playbook makes it repeatable, idempotent and reviewable in Git.

## ✨ What it does

| Role | Tag | What it configures |
|---|---|---|
| `common` | `common` | Base packages, timezone, time sync (chrony), automatic security updates, admin users with SSH keys, kernel network hardening (sysctl) |
| `ssh_hardening` | `ssh` | Key-only login, no root login, limited auth tries, idle timeouts, optional `AllowGroups`. Every change is validated with `sshd -t` before it is applied |
| `firewall` | `firewall` | UFW with default deny incoming, rate-limited SSH and an allow-list of application ports |
| `fail2ban` | `fail2ban` | Bans IPs after repeated failed SSH logins, reading from the systemd journal and banning through UFW |

### Designed to be safe

- **Lockout protection:** SSH is allowed in the firewall *before* UFW is enabled, and sshd config is validated before it is written
- **Dry runs:** run with `--check --diff` to see every change before it happens
- **Idempotent:** run it again at any time; only drift gets corrected
- **Override-friendly:** the hardening file is named `00-hardening.conf` so it wins over cloud-init's SSH defaults
- **CI:** every push runs a syntax check and `ansible-lint` in GitHub Actions

## 📋 Requirements

- Control machine: Ansible (ansible-core 2.15+)
- Target servers: Ubuntu 22.04 / 24.04 with SSH key access and sudo rights
- Collections: `community.general` and `ansible.posix` (see `requirements.yml`)

## 🚀 Quick start

~~~bash
git clone https://github.com/MComSA-OE/ansible-linux-hardening.git
cd ansible-linux-hardening

# Install the required collections
ansible-galaxy collection install -r requirements.yml

# Create your inventory and adjust the variables
cp inventory/hosts.example.ini inventory/hosts.ini
vim inventory/hosts.ini group_vars/all.yml

# Preview the changes, then apply them
ansible-playbook site.yml --check --diff
ansible-playbook site.yml

# Run only one part
ansible-playbook site.yml --tags ssh
~~~

> ⚠️ **Before disabling password login**, confirm that you can log in with an SSH key and keep a second session open until the run finishes.

## ⚙️ Main variables

All variables live in `group_vars/all.yml`.

| Variable | Default | Description |
|---|---|---|
| `admin_users` | `[]` | Admin accounts to create, each with a name and public SSH key |
| `ssh_port` | `22` | SSH port, used by sshd, UFW and fail2ban |
| `ssh_permit_root_login` | `"no"` | Allow root login over SSH |
| `ssh_password_authentication` | `"no"` | Allow password login over SSH |
| `ssh_allow_groups` | `[]` | Only members of these groups can log in over SSH |
| `firewall_allowed_tcp_ports` | `[80, 443]` | Extra TCP ports to open |
| `fail2ban_maxretry` | `5` | Failed logins before a ban |
| `fail2ban_bantime` | `1h` | Ban duration |
| `common_upgrade_packages` | `false` | Run a safe apt upgrade on every play |

## 📁 Project structure

~~~text
ansible-linux-hardening/
├── .github/workflows/lint.yml     # CI: syntax check + ansible-lint
├── ansible.cfg
├── requirements.yml               # required collections
├── site.yml                       # main playbook
├── inventory/
│   └── hosts.example.ini
├── group_vars/
│   └── all.yml                    # all tunable settings
└── roles/
    ├── common/
    ├── ssh_hardening/
    ├── firewall/
    └── fail2ban/
~~~

## 🗺️ Roadmap

- [ ] Molecule tests with Docker for every role
- [ ] RHEL / Rocky Linux support (firewalld, dnf)
- [ ] auditd rules and CIS benchmark checks
- [ ] Ansible Vault example for secrets

## 👤 Author

**Shai Madar** · IT & DevOps Engineer
[LinkedIn](https://www.linkedin.com/in/shai-madar) · [Email](mailto:shai@mcomsa.email)
