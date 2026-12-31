# Windows Event Log was cleared using wevtutil.exe
Sev: Low
Tactic: Impact (TA0040)
Tech: Inhibit System Recovery (T1490)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/windows-event-log-was-cleared-using-wevtutil-exe

## Description

A command-line utility was used to clear the Windows Event Log. It may be used to delete logs to cover the tracks of the malicious activity, making it harder to perform analysis.

## Attacker's goals

Delete logs to cover tracks of the malicious activity, making it harder to perform analysis.

## Investigative actions

[shared B0248]

## Variations (fields that differ from the rule above)

### Security Event Log was cleared using wevtutil.exe
Sev: High

### A Sensitive Windows Event Log was cleared using wevtutil.exe by an AI agent
Sev: Medium

### A Sensitive Windows Event Log was cleared using wevtutil.exe
Sev: Medium
