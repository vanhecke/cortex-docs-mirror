# Uncommon logging or time configuration command executed on an ESXi host
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
ReqData: VMware virtualization servers syslogs
Tags: Virtualization Command Execution
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-logging-or-time-configuration-command-executed-on-an-esxi-host

## Description

An uncommon logging or time configuration command (syslog, audit records, system time, clock, NTP, or PTP) was executed on a virtualization host. Attackers change the host clock or its time source to backdate their activity, or change logging to stop the host from recording or forwarding evidence.

## Attacker's goals

Backdate malicious activity on the hypervisor, or stop the host from recording or forwarding logs to hide evidence.

## Investigative actions

Confirm whether the command is part of a planned logging or time configuration change on this host. Review who initiated the session on the host around the execution time. Compare the current syslog, audit record, time, and NTP/PTP settings of the host to a known-good baseline.

## Variations (fields that differ from the rule above)

### Uncommon command changed the system time or time source of an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Stealth (TA0005)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Indicator Removal: Timestomp (T1070.006)

### Uncommon command tampered with log forwarding or retention on an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Defense Impairment (TA0112)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Disable or Modify Tools (T1685)

### Uncommon command changed the syslog configuration of an ESXi host
Sev: Low
Tactic: Execution (TA0002); Defense Impairment (TA0112)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Disable or Modify Tools (T1685)
