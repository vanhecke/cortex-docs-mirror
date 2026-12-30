# Uncommon ARP cache listing via arp.exe

ID: analytics/uncommon-arp-cache-listing-via-arp-exe
Severity: Low
Type: analytics_bioc
MITRE: System Network Configuration Discovery (T1016)
Tactics: Discovery (TA0007)
Data sources: XDR Agent

The arp.exe command is used to display and modify entries in the Address Resolution Protocol (ARP) cache. Adversaries may attempt to use the command to discover remote systems they could compromise.

## Goal

Adversaries may attempt to use the command to discover remote systems they could compromise.

## Response

Check whether the initiating process is allowed in your organization. (If the parent process is cmd.exe, check the process that spawned it).
