# Uncommon IP Configuration Listing via ipconfig.exe
Sev: Low
Tactic: Discovery (TA0007)
Tech: System Network Configuration Discovery (T1016)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/uncommon-ip-configuration-listing-via-ipconfig-exe

## Description

The 'ipconfig' command is used to display TCP/IP network configuration information and refresh the Dynamic Host Configuration Protocol (DHCP) and Domain Name System (DNS) settings. Adversaries may use the command to discover network configuration details.

## Attacker's goals

Attackers can use the ipconfig command to discover network configuration details.

## Investigative actions

Check whether the initiator process is benign or normal for the host and/or user performing it. Check whether additional discovery commands were executed from the same process.

## Variations (fields that differ from the rule above)

### Uncommon IP Configuration Listing via ipconfig.exe by an AI agent
