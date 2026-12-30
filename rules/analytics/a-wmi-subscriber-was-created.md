# A WMI subscriber was created

ID: analytics/a-wmi-subscriber-was-created
Severity: Informational
Type: analytics_bioc
MITRE: Event Triggered Execution: Windows Management Instrumentation Event Subscription (T1546.003)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Impacket Analytics

A WMI subscriber was created.

## Goal

Command execution and persistence on the host.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
