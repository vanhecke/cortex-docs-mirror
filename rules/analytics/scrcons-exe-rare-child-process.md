# Scrcons.exe Rare Child Process

ID: analytics/scrcons-exe-rare-child-process
Severity: Informational
Type: analytics_bioc
MITRE: Windows Management Instrumentation (T1047), Event Triggered Execution: Windows Management Instrumentation Event Subscription (T1546.003)
Tactics: Execution (TA0002), Persistence (TA0003)
Data sources: XDR Agent

The Windows Management Instrumentation (WMI) standard event consumer scrcons.exe executed a rare VBScript or PowerShell script. Executing a rare script can be an indication of local or remote code execution abuse by an attacker.

## Goal

The attacker is trying to gain Persistence via WMI script registration.

## Response

Search for any executions of the Managed Object Format (MOF) compiler mofcomp.exe and review the process that ran it. Review registered WMI ActiveScriptEventConsumer by running "WMIC /namespace:\root\default path ActiveScriptEventConsumer get *".

## Variation 1: Scrcons.exe Rare Child Process

Severity: Medium
