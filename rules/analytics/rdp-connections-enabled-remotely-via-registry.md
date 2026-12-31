# RDP connections enabled remotely via Registry
Sev: Low
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: Remote Desktop Protocol (T1021.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Enhanced RDP Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rdp-connections-enabled-remotely-via-registry

## Description

An attacker may remotely enable RDP connections to a machine by setting the fDenyTSConnections Registry key to 0.

## Attacker's goals

Remotely enable RDP on the host for lateral movement.

## Investigative actions

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Search for RDP sessions to this host and investigate them for malicious activities.

## Variations (fields that differ from the rule above)

### RDP connections enabled by a remote process via Registry

### RDP connections enabled remotely via Registry using WinRM
Tech: Remote Services: Remote Desktop Protocol (T1021.001); Remote Services: Windows Remote Management (T1021.006)
