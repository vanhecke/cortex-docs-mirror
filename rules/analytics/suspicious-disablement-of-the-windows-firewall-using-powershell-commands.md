# Suspicious disablement of the Windows Firewall using PowerShell commands

ID: analytics/suspicious-disablement-of-the-windows-firewall-using-powershell-commands
Severity: Medium
Type: analytics_bioc
MITRE: Disable or Modify System Firewall (T1686)
Tactics: Defense Impairment (TA0112)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

The Windows Firewall has been disabled using PowerShell. Malware may turn it off to exfiltrate data and communicate with C2 servers.

## Goal

An attacker may turn the firewall off to exfiltrate data and communicate with C2 servers.

## Response

Check Windows event logs to see the PowerShell command or script that was executed. Check whether the PowerShell command is benign or normal for the host and/or user performing it. Investigate the endpoint to determine if it's a legitimate process that disabled the firewall.

## Variation 1: Suspicious disablement of the Windows Firewall using PowerShell commands by an AI agent

Name: Suspicious disablement of the Windows Firewall using PowerShell commands by an AI agent
