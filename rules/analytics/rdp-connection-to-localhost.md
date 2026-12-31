# RDP Connection to localhost
Sev: Medium
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: Remote Desktop Protocol (T1021.001)
ReqData: XDR Agent
Tags: Enhanced RDP Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/rdp-connection-to-localhost

## Description

An RDP connection to localhost can be used for privilege escalation by leveraging Windows accessibility features.

## Attacker's goals

An attacker may initiate RDP tunneling for a more convenient and stable interface.

## Investigative actions

Identify the process/user performing RDP and check that it is authorized. Check whether the initiating process also connects to an external host.
