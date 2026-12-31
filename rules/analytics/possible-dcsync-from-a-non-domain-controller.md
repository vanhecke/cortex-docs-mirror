# Possible DCSync from a non domain controller
Sev: Low
Tactic: Credential Access (TA0006); Defense Impairment (TA0112)
Tech: OS Credential Dumping: DCSync (T1003.006); Rogue Domain Controller (T1207)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent with eXtended Threat Hunting (XTH)
Tags: Impacket Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-dcsync-from-a-non-domain-controller

## Description

Attackers may pose a compromised host as a DC to replicate data to it (DCSync).

## Attacker's goals

An attacker is trying to retrieve Active Directory data, including password hashes.

## Investigative actions

Check whether one of the machines is a new domain controller.

## Variations (fields that differ from the rule above)

### DCSync from a non domain controller from a non-standard process
Sev: High

### Large DCSync from a non domain controller by AppID
Sev: Medium

### Large DCSync from a non domain controller
Sev: Medium

### Possible DCSync from an internet-facing server
Sev: Medium

### DCSync from a non domain controller
