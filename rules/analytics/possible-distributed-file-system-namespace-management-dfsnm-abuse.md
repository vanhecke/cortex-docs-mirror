# Possible Distributed File System Namespace Management (DFSNM) abuse
Sev: High
Tactic: Credential Access (TA0006)
Tech: Forced Authentication (T1187); Adversary-in-the-Middle: Name Resolution Poisoning and SMB Relay (T1557.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-distributed-file-system-namespace-management-dfsnm-abuse

## Description

A possible abuse of Distributed File System Namespace Management (DFSNM).

## Attacker's goals

An attacker can abuse the Distributed File System Namespace Management protocol to coerce an authentication from a DC. This authentication can later be used for obtaining a DC certificate for DCSync.

## Investigative actions

Check for a suspicious process on the initiator. Check if the source host is a vulnerability scanner. Look for unusual AD CS certificate requests. Check for possible DCSync alerts.
