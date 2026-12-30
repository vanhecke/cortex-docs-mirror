# Suspicious PowerShell Enumeration of Running Processes

ID: analytics/suspicious-powershell-enumeration-of-running-processes
Severity: Informational
Type: analytics_bioc
MITRE: Process Discovery (T1057)
Tactics: Discovery (TA0007)
Data sources: XDR Agent

Attackers often enumerate running processes to find and disable security tools.

## Goal

Understand the type of host according to the processes running on it; find and disable security tools.

## Response

Verify whether the command that was executed is benign or normal for the host and/or user performing it (for example, it may be an IT script).

## Variation 1: Suspicious PowerShell Enumeration of Running Processes by an AI agent

Name: Suspicious PowerShell Enumeration of Running Processes by an AI agent
