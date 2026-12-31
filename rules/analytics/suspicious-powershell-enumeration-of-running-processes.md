# Suspicious PowerShell Enumeration of Running Processes
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Process Discovery (T1057)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-powershell-enumeration-of-running-processes

## Description

Attackers often enumerate running processes to find and disable security tools.

## Attacker's goals

Understand the type of host according to the processes running on it; find and disable security tools.

## Investigative actions

Verify whether the command that was executed is benign or normal for the host and/or user performing it (for example, it may be an IT script).

## Variations (fields that differ from the rule above)

### Suspicious PowerShell Enumeration of Running Processes by an AI agent
