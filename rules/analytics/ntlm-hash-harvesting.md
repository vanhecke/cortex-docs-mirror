# NTLM Hash Harvesting
Sev: Medium
Tactic: Credential Access (TA0006)
Tech: OS Credential Dumping (T1003)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ntlm-hash-harvesting

## Description

An unusual number of users has sent NTLM to a target in the last hour. This may be indicative of poisoning and NTLM hash harvesting.

## Attacker's goals

The attacker may attempt to extract NTLM hashes for credential access.

## Investigative actions

Check that the destination is not a server. Verify that the destination is not external to the organization.
