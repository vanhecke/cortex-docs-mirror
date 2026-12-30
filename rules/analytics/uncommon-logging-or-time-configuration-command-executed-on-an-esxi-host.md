# Uncommon logging or time configuration command executed on an ESXi host

ID: analytics/uncommon-logging-or-time-configuration-command-executed-on-an-esxi-host
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
Tactics: Execution (TA0002)
Data sources: VMware virtualization servers syslogs
Tags: Virtualization Command Execution

An uncommon logging or time configuration command (syslog, audit records, system time, clock, NTP, or PTP) was executed on a virtualization host. Attackers change the host clock or its time source to backdate their activity, or change logging to stop the host from recording or forwarding evidence.

## Goal

Backdate malicious activity on the hypervisor, or stop the host from recording or forwarding logs to hide evidence.

## Response

Confirm whether the command is part of a planned logging or time configuration change on this host. Review who initiated the session on the host around the execution time. Compare the current syslog, audit record, time, and NTP/PTP settings of the host to a known-good baseline.

## Variation 1: Uncommon command changed the system time or time source of an ESXi host

Name: Uncommon command changed the system time or time source of an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Indicator Removal: Timestomp (T1070.006)
Tactics: Execution (TA0002), Stealth (TA0005)

## Variation 2: Uncommon command tampered with log forwarding or retention on an ESXi host

Name: Uncommon command tampered with log forwarding or retention on an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Disable or Modify Tools (T1685)
Tactics: Execution (TA0002), Defense Impairment (TA0112)

## Variation 3: Uncommon command changed the syslog configuration of an ESXi host

Name: Uncommon command changed the syslog configuration of an ESXi host
Severity: Low
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Disable or Modify Tools (T1685)
Tactics: Execution (TA0002), Defense Impairment (TA0112)
