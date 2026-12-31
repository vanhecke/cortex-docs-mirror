# Uncommon routing table listing via route.exe
Sev: Low
Tactic: Discovery (TA0007)
Tech: System Network Configuration Discovery (T1016)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/uncommon-routing-table-listing-via-route-exe

## Description

The route.exe command is used to display and modify entries in the local IP routing table. Adversaries may attempt to use the command to discover remote systems they could compromise.

## Attacker's goals

Attackers can attempt to use the command to discover remote systems they could compromise.

## Investigative actions

Check whether the command line executed is benign or normal for the host and/or user performing it (e.g. an IT script).
