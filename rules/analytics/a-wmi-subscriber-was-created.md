# A WMI subscriber was created
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Event Triggered Execution: Windows Management Instrumentation Event Subscription (T1546.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Impacket Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-wmi-subscriber-was-created

## Description

A WMI subscriber was created.

## Attacker's goals

Command execution and persistence on the host.

## Investigative actions

[shared B0248]
