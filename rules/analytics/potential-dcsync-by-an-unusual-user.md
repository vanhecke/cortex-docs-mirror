# Potential DCSync by an unusual user

ID: analytics/potential-dcsync-by-an-unusual-user
Severity: Informational
Type: analytics_bioc
MITRE: OS Credential Dumping: DCSync (T1003.006), Rogue Domain Controller (T1207)
Tactics: Credential Access (TA0006), Defense Impairment (TA0112)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

Attackers may leverage the domain replication process to extract sensitive information (DCSync).

## Goal

An attacker is trying to retrieve Active Directory data, including password hashes.

## Response

Check whether the replicating account is an account that should initiate a DC synchronization.* Check the role of the account, and see if it should initiate a DC synchronization.* Check if the account performing the DCSync is related to a new DC.* Find the source host of the DCSync (correlate between event 4662 and 4624 based on the field 'Logon ID').* Check if the account was recently added to an administrative groups/had new sensitive privileges assigned to it.* Monitor suspicious traffic to/from the host to identify lateral movement or access to sensitive resources.

## Variation 1: Possible DCSync by an unusual user

Name: Possible DCSync by an unusual user
Severity: Low
