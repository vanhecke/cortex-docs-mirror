# Rare Windows Remote Management (WinRM) HTTP Activity

ID: analytics/rare-windows-remote-management-winrm-http-activity
Severity: Low
Type: analytics_bioc
MITRE: Remote Services (T1021)
Tactics: Lateral Movement (TA0008)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent
Tags: NDR Lateral Movement Analytics

The endpoint performed unfamiliar WinRM HTTP activity to a remote host.

## Goal

Attackers may use WinRM to execute code on remote hosts, in an attempt to gain persistence or move laterally in the network.

## Response

Correlate the WinRM HTTP request from the source host and understand which software initiated it. Verify that this isn't IT activity.
