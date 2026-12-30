# Suspicious Encrypting File System Remote call (EFSRPC) to domain controller

ID: analytics/suspicious-encrypting-file-system-remote-call-efsrpc-to-domain-controller
Severity: Medium
Type: analytics_bioc
MITRE: Use Alternate Authentication Material: Pass the Hash (T1550.002)
Tactics: Lateral Movement (TA0008)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent with eXtended Threat Hunting (XTH)

An Encrypting File System Remote call (EFSRPC) was made to a domain controller.

## Goal

An attacker is attempting to steal credentials and move laterally within a network.

## Response

Check for suspicious processes on the host. Check if the source host is a vulnerability scanner. Look for following suspicious connections using the DC machine account.
