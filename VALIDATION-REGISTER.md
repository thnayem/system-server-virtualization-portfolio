# System and Server Validation Register

This register distinguishes production-related experience, technical review and lab tests that have actually been executed. The presence of a script or procedure does not prove it has been tested on every supported platform.

## Status definitions

| Status | Meaning |
|---|---|
| Production experience (descriptive) | I have supported related operational work. Public examples are sanitized and are not employer system records. |
| Lab tested | Executed in a controlled environment; platform, release, date, method and observed result are recorded. |
| Reviewed | Reviewed for technical consistency, but not executed end-to-end. |
| Not yet validated | Documentation exists, but execution evidence has not been recorded here. |

## Current validation register

| Area / reference | Current status | Evidence available in this portfolio | What remains before claiming validation |
|---|---|---|---|
| PowerShell server inventory script | Not yet validated across supported Windows versions | Read-only script and usage notes | Record Windows edition/build, PowerShell version, execution date, sample sanitized output and errors |
| Bash server inventory script | Not yet validated across supported Linux distributions | Read-only script and usage notes | Record distribution/release, shell version, execution date, sanitized output and errors |
| Windows Server administration references | Not yet validated in this register | AD DS, DNS, DHCP, Group Policy and file-service guidance | Record server edition/build and the specific lab test and observed outcome |
| Ubuntu / RHEL / CentOS references | Not yet validated in this register | OS administration and troubleshooting notes | Record exact release, package/service versions and test results; retain CentOS 8 as legacy/EOL context |
| VMware ESXi and virtual machine references | Not yet validated in this register | Hypervisor, virtual networking and VM lifecycle guidance | Record ESXi build, hardware compatibility context, datastore/network checks and observed VM operation |
| Backup and recovery guidance | Not yet validated in this register | Backup and restore planning notes | Record a controlled restore test, recovery result and measured RPO/RTO only when actually observed |

## Record an executed test

For each test, capture:

- **Reference:** script, page or procedure tested
- **Environment:** OS edition/release, product version, hardware or virtual platform
- **Date:** execution date
- **Method:** scenario, preconditions and steps at a high level
- **Expected result:** intended outcome
- **Observed result:** actual output or behavior
- **Evidence:** sanitized logs, screenshots or test notes
- **Limitations:** permissions, dependencies, untested releases and known gaps

## Evidence and publication rules

- Review script output before sharing; it may reveal hostnames, usernames, IP addresses, serial numbers, mount points or installed software.
- Do not publish credentials, private keys, backup archives, employer inventories or internal system details.
- A script described as read-only should still be reviewed and tested in a controlled environment before operational use.
- A completed backup job is not proof of recoverability. Record a restore test before claiming recovery validation.
- State the exact OS and product release; do not imply compatibility with every version.

_Last reviewed: 30 November 2026. This register is a documentation baseline, not evidence that the listed tests have already been executed._