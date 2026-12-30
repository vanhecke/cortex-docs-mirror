# Uncommon IP Configuration Listing via ipconfig.exe

ID: analytics/uncommon-ip-configuration-listing-via-ipconfig-exe
Severity: Low
Type: analytics_bioc
MITRE: System Network Configuration Discovery (T1016)
Tactics: Discovery (TA0007)
Data sources: XDR Agent

The 'ipconfig' command is used to display TCP/IP network configuration information and refresh the Dynamic Host Configuration Protocol (DHCP) and Domain Name System (DNS) settings. Adversaries may use the command to discover network configuration details.

## Goal

Attackers can use the ipconfig command to discover network configuration details.

## Response

Check whether the initiator process is benign or normal for the host and/or user performing it. Check whether additional discovery commands were executed from the same process.

## Variation 1: Uncommon IP Configuration Listing via ipconfig.exe by an AI agent

Name: Uncommon IP Configuration Listing via ipconfig.exe by an AI agent
