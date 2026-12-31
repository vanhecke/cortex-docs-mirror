# Unusual Encrypting File System Remote call (EFSRPC) to domain controller
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Forced Authentication (T1187); Adversary-in-the-Middle: Name Resolution Poisoning and SMB Relay (T1557.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-encrypting-file-system-remote-call-efsrpc-to-domain-controller

## Description

An unusual Encrypting File System Remote call (EFSRPC) was made to a domain controller.

## Attacker's goals

An attacker can abuse the Encrypting File System Remote Protocol to coerce authentication from a DC. This authentication can later be used for obtaining a DC certificate for DCSync.

## Investigative actions

Check for a suspicious process on the initiator. Check if the source host is a vulnerability scanner. Check for unusual connections from the server of the requested file location (it may be a relay server). Look for unusual AD CS certificate requests. Look for following suspicious connections using the DC machine account. Check for possible DCSync alerts.

## Variations (fields that differ from the rule above)

### A suspicious Encrypting File System Remote call (EFSRPC) was made to a domain controller
Sev: Medium

### Abnormal Encrypting File System Remote call (EFSRPC) to domain controller using EfsRpcFileKeyInfo for the first time

**Description:**
An abnormal EfsRpcFileKeyInfo Encrypting File System Remote call (EFSRPC) was made to a domain controller for the first time.

### Abnormal Encrypting File System Remote call (EFSRPC) to domain controller using EfsRpcFileKeyInfo
Sev: Informational

**Description:**
An abnormal EfsRpcFileKeyInfo Encrypting File System Remote call (EFSRPC) was made to a domain controller.
