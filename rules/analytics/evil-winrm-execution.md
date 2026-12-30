# Evil-WinRM execution

ID: analytics/evil-winrm-execution
Severity: Medium
Type: analytics_bioc
MITRE: Remote Services: Windows Remote Management (T1021.006)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

The post exploitation tool Evil-WinRM was executed by a remote host.

## Goal

Attacker may use Evil-WinRM, as a post-exploitation tool, to execute commands on a remote hosts, in an attempt to gain persistence or move laterally in the network.

## Response

Track the WinRM HTTP/S traffic (ports 5985/5986) to the host to identify the remote host. Inspect the system for additional suspicious activity by WinRM (for example by wsmprovhost.exe).
