# Remote WMI process execution

ID: analytics/remote-wmi-process-execution
Severity: Medium
Type: analytics_bioc
MITRE: Remote Services (T1021), Remote Services: Windows Remote Management (T1021.006)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent
Tags: Impacket Analytics

A host that rarely initiates WMI to other remote hosts triggered a remote process execution by using WMI RPC.

## Goal

Perform lateral movement to new hosts to expand the foothold within a network.

## Response

Investigate the processes being spawned on the host for malicious activities. Correlate the RPC call from the source host and understand which process or software initiated it.

## Variation 1: Suspicious remote WMI process execution

Name: Suspicious remote WMI process execution
Severity: High
Description: A host that rarely initiates WMI to other remote hosts triggered a suspicious remote process execution by using WMI RPC.
