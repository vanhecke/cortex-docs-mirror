# Rare Windows Remote Management (WinRM) HTTP Activity
Sev: Low
Tactic: Lateral Movement (TA0008)
Tech: Remote Services (T1021)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent
Tags: NDR Lateral Movement Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-windows-remote-management-winrm-http-activity

## Description

The endpoint performed unfamiliar WinRM HTTP activity to a remote host.

## Attacker's goals

Attackers may use WinRM to execute code on remote hosts, in an attempt to gain persistence or move laterally in the network.

## Investigative actions

Correlate the WinRM HTTP request from the source host and understand which software initiated it. Verify that this isn't IT activity.
