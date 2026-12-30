# Suspicious usage of File Server Remote VSS Protocol (FSRVP)

ID: analytics/suspicious-usage-of-file-server-remote-vss-protocol-fsrvp
Severity: High
Type: analytics_bioc
MITRE: Use Alternate Authentication Material: Pass the Hash (T1550.002)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent

A suspicious usage of File Server Remote VSS Protocol (FSRVP) was done.

## Goal

An attacker is attempting to steal credentials and move laterally within a network.

## Response

Check for suspicious processes on the source host. Check if the source host is a vulnerability scanner. Look for additional suspicious activities by users.
