# Possible DCSync attack

ID: analytics/possible-dcsync-attack
Severity: Informational
Type: analytics_bioc
MITRE: OS Credential Dumping: DCSync (T1003.006)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A GetNCChanges replication request was observed that requests all changes for an object (USN starting from 0 with no up-to-date vector), which may indicate an attempt to dump credentials.

## Goal

An attacker can abuse replication to dump credentials from the Domain Controller.

## Response

Check for a suspicious process on the initiator. Check for users that logged-in to the actor ip and investigate their actions. Check for indicators of compromise on the actor ip.

## Variation 1: Possible DCSync attack using Impacket-like tool

Name: Possible DCSync attack using Impacket-like tool
Severity: Medium
Description: A GetNCChanges replication request was observed that requests all changes for a single object, with parameters matching a known Impacket secretsdump DCSync signature.

## Variation 2: Possible DCSync attack using Mimikatz-like tool

Name: Possible DCSync attack using Mimikatz-like tool
Severity: Low
Description: A GetNCChanges replication request was observed that requests all changes for a single object, with parameters matching a known Mimikatz lsadump::dcsync signature.

## Variation 3: Possible DCSync attack using unknown tool

Name: Possible DCSync attack using unknown tool
Severity: Low
Description: A GetNCChanges replication request was observed with parameters that resemble known credential dumping tools, though the specific tool could not be identified.
