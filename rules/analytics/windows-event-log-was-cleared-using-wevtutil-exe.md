# Windows Event Log was cleared using wevtutil.exe

ID: analytics/windows-event-log-was-cleared-using-wevtutil-exe
Severity: Low
Type: analytics_bioc
MITRE: Inhibit System Recovery (T1490)
Tactics: Impact (TA0040)
Data sources: XDR Agent

A command-line utility was used to clear the Windows Event Log. It may be used to delete logs to cover the tracks of the malicious activity, making it harder to perform analysis.

## Goal

Delete logs to cover tracks of the malicious activity, making it harder to perform analysis.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Security Event Log was cleared using wevtutil.exe

Name: Security Event Log was cleared using wevtutil.exe
Severity: High

## Variation 2: A Sensitive Windows Event Log was cleared using wevtutil.exe by an AI agent

Name: A Sensitive Windows Event Log was cleared using wevtutil.exe by an AI agent
Severity: Medium

## Variation 3: A Sensitive Windows Event Log was cleared using wevtutil.exe

Name: A Sensitive Windows Event Log was cleared using wevtutil.exe
Severity: Medium
