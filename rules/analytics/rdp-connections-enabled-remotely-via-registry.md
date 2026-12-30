# RDP connections enabled remotely via Registry

ID: analytics/rdp-connections-enabled-remotely-via-registry
Severity: Low
Type: analytics_bioc
MITRE: Remote Services: Remote Desktop Protocol (T1021.001)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Enhanced RDP Analytics

An attacker may remotely enable RDP connections to a machine by setting the fDenyTSConnections Registry key to 0.

## Goal

Remotely enable RDP on the host for lateral movement.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Search for RDP sessions to this host and investigate them for malicious activities.

## Variation 1: RDP connections enabled by a remote process via Registry

Name: RDP connections enabled by a remote process via Registry

## Variation 2: RDP connections enabled remotely via Registry using WinRM

Name: RDP connections enabled remotely via Registry using WinRM
MITRE: Remote Services: Remote Desktop Protocol (T1021.001), Remote Services: Windows Remote Management (T1021.006)
