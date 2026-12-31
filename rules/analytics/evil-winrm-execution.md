# Evil-WinRM execution
Sev: Medium
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: Windows Remote Management (T1021.006)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/evil-winrm-execution

## Description

The post exploitation tool Evil-WinRM was executed by a remote host.

## Attacker's goals

Attacker may use Evil-WinRM, as a post-exploitation tool, to execute commands on a remote hosts, in an attempt to gain persistence or move laterally in the network.

## Investigative actions

Track the WinRM HTTP/S traffic (ports 5985/5986) to the host to identify the remote host. Inspect the system for additional suspicious activity by WinRM (for example by wsmprovhost.exe).
