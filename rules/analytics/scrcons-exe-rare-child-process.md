# Scrcons.exe Rare Child Process
Sev: Informational
Tactic: Execution (TA0002); Persistence (TA0003)
Tech: Windows Management Instrumentation (T1047); Event Triggered Execution: Windows Management Instrumentation Event Subscription (T1546.003)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/scrcons-exe-rare-child-process

## Description

The Windows Management Instrumentation (WMI) standard event consumer scrcons.exe executed a rare VBScript or PowerShell script. Executing a rare script can be an indication of local or remote code execution abuse by an attacker.

## Attacker's goals

The attacker is trying to gain Persistence via WMI script registration.

## Investigative actions

Search for any executions of the Managed Object Format (MOF) compiler mofcomp.exe and review the process that ran it. Review registered WMI ActiveScriptEventConsumer by running "WMIC /namespace:\root\default path ActiveScriptEventConsumer get *".

## Variations (fields that differ from the rule above)

### Scrcons.exe Rare Child Process
Sev: Medium
