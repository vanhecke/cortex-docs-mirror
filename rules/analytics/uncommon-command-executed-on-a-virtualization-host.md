# Uncommon command executed on a virtualization host
Sev: Low
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
ReqData: VMware virtualization servers syslogs
Tags: Virtualization Command Execution
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-command-executed-on-a-virtualization-host

## Description

An uncommon command was executed on a virtualization host, and that command is rarely seen running on virtualization hosts in the environment. This behavior may indicate an adversary who gained access to the hypervisor management plane and is running interactive shells, account-manipulation, or audit-tampering commands.

## Attacker's goals

Execute tooling, shells, account-manipulation, or defense-evasion commands directly on the virtualization management plane.

## Investigative actions

Confirm whether the command is part of a legitimate change / maintenance activity on this host. Review who initiated the session on the host around the execution time. Check whether the same uncommon command appears on other virtualization hosts.
