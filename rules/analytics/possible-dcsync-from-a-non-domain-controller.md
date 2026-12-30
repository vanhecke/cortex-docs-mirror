# Possible DCSync from a non domain controller

ID: analytics/possible-dcsync-from-a-non-domain-controller
Severity: Low
Type: analytics_bioc
MITRE: OS Credential Dumping: DCSync (T1003.006), Rogue Domain Controller (T1207)
Tactics: Credential Access (TA0006), Defense Impairment (TA0112)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent with eXtended Threat Hunting (XTH)
Tags: Impacket Analytics

Attackers may pose a compromised host as a DC to replicate data to it (DCSync).

## Goal

An attacker is trying to retrieve Active Directory data, including password hashes.

## Response

Check whether one of the machines is a new domain controller.

## Variation 1: DCSync from a non domain controller from a non-standard process

Name: DCSync from a non domain controller from a non-standard process
Severity: High

## Variation 2: Large DCSync from a non domain controller by AppID

Name: Large DCSync from a non domain controller by AppID
Severity: Medium

## Variation 3: Large DCSync from a non domain controller

Name: Large DCSync from a non domain controller
Severity: Medium

## Variation 4: Possible DCSync from an internet-facing server

Name: Possible DCSync from an internet-facing server
Severity: Medium

## Variation 5: DCSync from a non domain controller

Name: DCSync from a non domain controller
