# Suspicious disablement of the Windows Firewall using PowerShell commands
Sev: Medium
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify System Firewall (T1686)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-disablement-of-the-windows-firewall-using-powershell-commands

## Description

The Windows Firewall has been disabled using PowerShell. Malware may turn it off to exfiltrate data and communicate with C2 servers.

## Attacker's goals

An attacker may turn the firewall off to exfiltrate data and communicate with C2 servers.

## Investigative actions

Check Windows event logs to see the PowerShell command or script that was executed. Check whether the PowerShell command is benign or normal for the host and/or user performing it. Investigate the endpoint to determine if it's a legitimate process that disabled the firewall.

## Variations (fields that differ from the rule above)

### Suspicious disablement of the Windows Firewall using PowerShell commands by an AI agent
