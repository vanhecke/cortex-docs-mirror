# Suspicious usage of File Server Remote VSS Protocol (FSRVP)
Sev: High
Tactic: Lateral Movement (TA0008)
Tech: Use Alternate Authentication Material: Pass the Hash (T1550.002)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-usage-of-file-server-remote-vss-protocol-fsrvp

## Description

A suspicious usage of File Server Remote VSS Protocol (FSRVP) was done.

## Attacker's goals

An attacker is attempting to steal credentials and move laterally within a network.

## Investigative actions

Check for suspicious processes on the source host. Check if the source host is a vulnerability scanner. Look for additional suspicious activities by users.
