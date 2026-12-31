# Potential DCSync by an unusual user
Sev: Informational
Tactic: Credential Access (TA0006); Defense Impairment (TA0112)
Tech: OS Credential Dumping: DCSync (T1003.006); Rogue Domain Controller (T1207)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/potential-dcsync-by-an-unusual-user

## Description

Attackers may leverage the domain replication process to extract sensitive information (DCSync).

## Attacker's goals

An attacker is trying to retrieve Active Directory data, including password hashes.

## Investigative actions

Check whether the replicating account is an account that should initiate a DC synchronization.* Check the role of the account, and see if it should initiate a DC synchronization.* Check if the account performing the DCSync is related to a new DC.* Find the source host of the DCSync (correlate between event 4662 and 4624 based on the field 'Logon ID').* Check if the account was recently added to an administrative groups/had new sensitive privileges assigned to it.* Monitor suspicious traffic to/from the host to identify lateral movement or access to sensitive resources.

## Variations (fields that differ from the rule above)

### Possible DCSync by an unusual user
Sev: Low
