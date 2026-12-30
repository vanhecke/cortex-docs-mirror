# Uncommon command executed on a virtualization host

ID: analytics/uncommon-command-executed-on-a-virtualization-host
Severity: Low
Type: analytics_bioc
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
Tactics: Execution (TA0002)
Data sources: VMware virtualization servers syslogs
Tags: Virtualization Command Execution

An uncommon command was executed on a virtualization host, and that command is rarely seen running on virtualization hosts in the environment. This behavior may indicate an adversary who gained access to the hypervisor management plane and is running interactive shells, account-manipulation, or audit-tampering commands.

## Goal

Execute tooling, shells, account-manipulation, or defense-evasion commands directly on the virtualization management plane.

## Response

Confirm whether the command is part of a legitimate change / maintenance activity on this host. Review who initiated the session on the host around the execution time. Check whether the same uncommon command appears on other virtualization hosts.
