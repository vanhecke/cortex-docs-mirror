# Uncommon ARP cache listing via arp.exe
Sev: Low
Tactic: Discovery (TA0007)
Tech: System Network Configuration Discovery (T1016)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/uncommon-arp-cache-listing-via-arp-exe

## Description

The arp.exe command is used to display and modify entries in the Address Resolution Protocol (ARP) cache. Adversaries may attempt to use the command to discover remote systems they could compromise.

## Attacker's goals

Adversaries may attempt to use the command to discover remote systems they could compromise.

## Investigative actions

Check whether the initiating process is allowed in your organization. (If the parent process is cmd.exe, check the process that spawned it).
