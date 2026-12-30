# Possible Distributed File System Namespace Management (DFSNM) abuse

ID: analytics/possible-distributed-file-system-namespace-management-dfsnm-abuse
Severity: High
Type: analytics_bioc
MITRE: Forced Authentication (T1187), Adversary-in-the-Middle: Name Resolution Poisoning and SMB Relay (T1557.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

A possible abuse of Distributed File System Namespace Management (DFSNM).

## Goal

An attacker can abuse the Distributed File System Namespace Management protocol to coerce an authentication from a DC. This authentication can later be used for obtaining a DC certificate for DCSync.

## Response

Check for a suspicious process on the initiator. Check if the source host is a vulnerability scanner. Look for unusual AD CS certificate requests. Check for possible DCSync alerts.
