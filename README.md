# System Administration & Server Virtualization Documentation

**Windows Server | Linux | VMware | Virtualization | Storage & Backup**

This repository is a technical documentation workspace for server and systems administration. It contains platform notes, sanitized operational references, independent lab work, administration scripts and infrastructure design examples.

## Documentation scope

| Platform / Area | Topics |
|---|---|
| Windows Server | Installation, AD DS, DNS, DHCP, Group Policy, file services, patching, backup and troubleshooting |
| Ubuntu Server 24.04 LTS | Users, permissions, SSH, networking, storage, services, hosting, hardening and performance |
| RHEL 9 / CentOS 8 | Packages, users, SSH, networking, services, storage, firewalld, SELinux and troubleshooting |
| VMware ESXi | Hardware readiness, hypervisor installation, management networking, datastores, vSwitches and VM lifecycle |
| Operations | Maintenance, monitoring, backup, recovery, remote troubleshooting and service continuity |
| Automation | Read-only PowerShell and Bash inventory scripts |

![Illustrative server and virtualization overview](./docs/server-platform-overview.svg)

## Browse the repository

- [Windows Server](windows-server/README.md)
- [Ubuntu Server 24.04 LTS](linux/ubuntu-24.04/README.md)
- [Red Hat Enterprise Linux 9](linux/rhel-9/README.md)
- [CentOS Linux 8 - legacy/EOL](linux/centos-8/README.md)
  - [Dedicated LanCache server](linux/centos-8/lancache-server.md)
- [VMware ESXi and hardware setup](vmware/esxi/README.md)
- [Virtual machines for infrastructure services](vmware/virtual-machines/README.md)
- [PowerShell examples](scripts/powershell/README.md)
- [Bash examples](scripts/bash/README.md)
- [Linux terminal tips and tricks](linux/tips-and-tricks/linux-terminal-productivity-tips.md)
- [Operations and maintenance](operations/README.md)
- [Infrastructure design references](design/README.md)
- [Server operations case studies](case-studies/README.md)

## Administration scripts

- [PowerShell server inventory](scripts/powershell/Get-ServerInventory.ps1) collects Windows host, adapter, IP, volume and service information. It is read-only.
- [Bash server inventory](scripts/bash/server-inventory.sh) collects Linux host, network, storage, memory and systemd information. It is read-only.

These scripts support initial inventory and documentation. They are not full monitoring or auditing solutions. Review output before sharing because it may contain host and network details.

## Operational approach

Before installing or changing a server, assess compute, memory, storage, network, DNS, time synchronization, access, monitoring and backup requirements. During troubleshooting, correlate the reported symptom with recent changes, logs, service state, resource usage and dependencies.

After remediation, validate the service from the user's perspective. For backup and recovery, distinguish a successful backup job from a tested restore. Document the procedure, expected result, limitations and recovery path.

## Version and compatibility notes

- Windows Server pages cover the 2022 and 2025 release families. Check edition, build, licensing and application compatibility.
- Ubuntu pages target Ubuntu Server 24.04 LTS.
- RHEL and CentOS instructions depend on release and support lifecycle.
- CentOS 8 is end-of-life and should not be selected for a new production deployment.
- Check VMware hardware and release compatibility before installation.

## Content classification and safe use

Content may be a sanitized reference, independent lab/demo, design note or high-level operational example. It is not necessarily a production configuration. Check the platform and software release before applying any procedure.

Do not publish credentials, private keys, production backups, customer information, internal hostnames, management addresses or employer-confidential material. Review script output and configuration examples before sharing or running them.

## Related technical repositories

- [Network Engineering](https://github.com/thnayem/network-engineering-portfolio)
- [Enterprise IT Operations](https://github.com/thnayem/enterprise-it-operations-portfolio)
- [Web Projects & Deployment](https://github.com/thnayem/app-web-design-development-deployment-portfolio)

[Professional Portfolio Website](https://thnayem.github.io/) · [LinkedIn](https://www.linkedin.com/in/thnayem/)

---
Maintained by [Md. Tanvir Hossain](https://github.com/thnayem).

## Licensing

This repository uses separate licenses by content type:

- **MIT License** ([LICENSE](./LICENSE)): applies to original PowerShell/Bash scripts, automation code, and software code authored by Md. Tanvir Hossain.
- **CC BY 4.0** ([LICENSE-CC-BY-4.0](./LICENSE-CC-BY-4.0)): applies to original technical documentation, tutorials, written explanations, and diagrams authored by Md. Tanvir Hossain. Reuse requires appropriate attribution and an indication of changes.

Copyright © 2026 Md. Tanvir Hossain. Third-party materials, vendor assets, trademarks, and content whose rights belong to others are excluded and remain subject to their respective terms. The licenses apply only to original material that I am authorized to license.
