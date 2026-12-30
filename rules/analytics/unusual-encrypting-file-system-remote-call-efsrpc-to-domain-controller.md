# Unusual Encrypting File System Remote call (EFSRPC) to domain controller

ID: analytics/unusual-encrypting-file-system-remote-call-efsrpc-to-domain-controller
Severity: Low
Type: analytics_bioc
MITRE: Forced Authentication (T1187), Adversary-in-the-Middle: Name Resolution Poisoning and SMB Relay (T1557.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

An unusual Encrypting File System Remote call (EFSRPC) was made to a domain controller.

## Goal

An attacker can abuse the Encrypting File System Remote Protocol to coerce authentication from a DC. This authentication can later be used for obtaining a DC certificate for DCSync.

## Response

Check for a suspicious process on the initiator. Check if the source host is a vulnerability scanner. Check for unusual connections from the server of the requested file location (it may be a relay server). Look for unusual AD CS certificate requests. Look for following suspicious connections using the DC machine account. Check for possible DCSync alerts.

## Variation 1: A suspicious Encrypting File System Remote call (EFSRPC) was made to a domain controller

Name: A suspicious Encrypting File System Remote call (EFSRPC) was made to a domain controller
Severity: Medium

## Variation 2: Abnormal Encrypting File System Remote call (EFSRPC) to domain controller using EfsRpcFileKeyInfo for the first time

Name: Abnormal Encrypting File System Remote call (EFSRPC) to domain controller using EfsRpcFileKeyInfo for the first time
Description: An abnormal EfsRpcFileKeyInfo Encrypting File System Remote call (EFSRPC) was made to a domain controller for the first time.

## Variation 3: Abnormal Encrypting File System Remote call (EFSRPC) to domain controller using EfsRpcFileKeyInfo

Name: Abnormal Encrypting File System Remote call (EFSRPC) to domain controller using EfsRpcFileKeyInfo
Severity: Informational
Description: An abnormal EfsRpcFileKeyInfo Encrypting File System Remote call (EFSRPC) was made to a domain controller.
