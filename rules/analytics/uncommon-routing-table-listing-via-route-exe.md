# Uncommon routing table listing via route.exe

ID: analytics/uncommon-routing-table-listing-via-route-exe
Severity: Low
Type: analytics_bioc
MITRE: System Network Configuration Discovery (T1016)
Tactics: Discovery (TA0007)
Data sources: XDR Agent

The route.exe command is used to display and modify entries in the local IP routing table. Adversaries may attempt to use the command to discover remote systems they could compromise.

## Goal

Attackers can attempt to use the command to discover remote systems they could compromise.

## Response

Check whether the command line executed is benign or normal for the host and/or user performing it (e.g. an IT script).
