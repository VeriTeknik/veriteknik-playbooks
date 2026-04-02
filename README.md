# veriteknik-playbooks

OS-aware DevOps playbooks for the Morpheus agent. Each playbook is a YAML file with per-distro command variants that automatically adapt to the target server's operating system.

## Structure

```
playbooks/
  health-check.yml        # System health: CPU, memory, disk, services, network
  nginx-troubleshoot.yml  # Nginx: status, config test, logs, connections
  security-audit.yml      # Security: failed logins, ports, firewall, updates
  disk-cleanup.yml        # Disk: usage analysis, caches, old logs, Docker
```

## Playbook Format

```yaml
name: Display Name
description: What this playbook does
tags: [category1, category2]
classification: safe | moderate | dangerous

steps:
  - name: step_identifier
    description: What this step does
    command:
      debian: "apt list --upgradable 2>/dev/null"
      rhel: "dnf check-update 2>/dev/null"
      alpine: "apk version -v -l '<' 2>/dev/null"
      default: "echo 'Not supported on this OS'"
    continueOnError: false
    timeoutMs: 30000
```

## Command Resolution

The Morpheus agent detects the server's OS via `/etc/os-release` and resolves commands in this order:

1. **distroId** (e.g. `ubuntu`, `almalinux`, `alpine`)
2. **family** (e.g. `debian`, `rhel`, `suse`, `arch`)
3. **init** (e.g. `systemd`, `openrc`, `freebsd-rc`)
4. **default** (fallback)

## Supported OS Families

| Family | Distros | Package Manager |
|--------|---------|-----------------|
| debian | Ubuntu, Debian, Mint, Kali, Raspbian | apt |
| rhel | RHEL, CentOS, Fedora, Rocky, AlmaLinux, Amazon Linux | dnf/yum |
| alpine | Alpine Linux | apk |
| suse | openSUSE, SLES | zypper |
| arch | Arch, Manjaro, EndeavourOS | pacman |
| freebsd | FreeBSD | pkg |
| openbsd | OpenBSD | pkg_add |
| gentoo | Gentoo | emerge |

## Sync

Playbooks sync to the Morpheus app automatically on push to `main` via GitHub webhook. The webhook endpoint verifies HMAC-SHA256 signatures.

## Contributing

1. Create a new YAML file in `playbooks/`
2. Follow the format above
3. Include `default` command variant for maximum compatibility
4. Test with multiple OS families
5. Open a PR
