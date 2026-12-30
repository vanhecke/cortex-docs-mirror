# NTLM Hash Harvesting

ID: analytics/ntlm-hash-harvesting
Severity: Medium
Type: analytics
MITRE: OS Credential Dumping (T1003)
Tactics: Credential Access (TA0006)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent
Modules: Identity Analytics

An unusual number of users has sent NTLM to a target in the last hour. This may be indicative of poisoning and NTLM hash harvesting.

## Goal

The attacker may attempt to extract NTLM hashes for credential access.

## Response

Check that the destination is not a server. Verify that the destination is not external to the organization.
