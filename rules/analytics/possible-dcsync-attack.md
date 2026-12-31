# Possible DCSync attack
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: OS Credential Dumping: DCSync (T1003.006)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-dcsync-attack

## Description

A GetNCChanges replication request was observed that requests all changes for an object (USN starting from 0 with no up-to-date vector), which may indicate an attempt to dump credentials.

## Attacker's goals

An attacker can abuse replication to dump credentials from the Domain Controller.

## Investigative actions

Check for a suspicious process on the initiator. Check for users that logged-in to the actor ip and investigate their actions. Check for indicators of compromise on the actor ip.

## Variations (fields that differ from the rule above)

### Possible DCSync attack using Impacket-like tool
Sev: Medium

**Description:**
A GetNCChanges replication request was observed that requests all changes for a single object, with parameters matching a known Impacket secretsdump DCSync signature.

### Possible DCSync attack using Mimikatz-like tool
Sev: Low

**Description:**
A GetNCChanges replication request was observed that requests all changes for a single object, with parameters matching a known Mimikatz lsadump::dcsync signature.

### Possible DCSync attack using unknown tool
Sev: Low

**Description:**
A GetNCChanges replication request was observed with parameters that resemble known credential dumping tools, though the specific tool could not be identified.
