# Suspicious usage of Microsoft's Active Directory PowerShell module remote discovery cmdlet

ID: analytics/suspicious-usage-of-microsoft-s-active-directory-powershell-module-remote-discovery-cmdlet
Severity: Informational
Type: analytics_bioc
MITRE: Remote System Discovery (T1018)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An attacker may use one of Microsoft's Active Directory PowerShell module remote discovery cmdlet to reconnaissance the network.

## Goal

Collect information about the host, network and user configuration for lateral movement and privilege escalation.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Understand what information the attacker had gathered from the command and investigate relevant assets.
