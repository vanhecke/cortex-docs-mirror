# Suspicious disablement of the Windows Firewall

ID: analytics/suspicious-disablement-of-the-windows-firewall
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify System Firewall (T1686)
Tactics: Defense Impairment (TA0112)
Data sources: XDR Agent

The Windows Firewall has been disabled. Malware may turn it off to exfiltrate data and communicate with C2 servers.

## Goal

An attacker may turn the firewall off to exfiltrate data and communicate with C2 servers.

## Response

Check whether the command line executed is benign or normal for the host and/or user performing it. Investigate the endpoint to determine if the process is legitimately disabling the firewall.
