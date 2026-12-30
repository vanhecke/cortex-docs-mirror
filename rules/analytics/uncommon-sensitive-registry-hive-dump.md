# Uncommon sensitive registry hive dump

ID: analytics/uncommon-sensitive-registry-hive-dump
Severity: Low
Type: analytics_bioc
MITRE: OS Credential Dumping (T1003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

A sensitive registry hive was extracted, which is used for accessing credentials.

## Goal

Adversary may attempt to extract credentials from the Windows Registry Credentials can then be used to perform lateral movement and access restricted information.

## Response

Investigate the process that tried to access the registry hive. Investigate the actions of the user for which his credentials were stored in the registry hive.

## Variation 1: Uncommon sensitive registry hive dump by unsigned and rare process

Name: Uncommon sensitive registry hive dump by unsigned and rare process
Severity: High

## Variation 2: Uncommon sensitive registry hive dump by injected process

Name: Uncommon sensitive registry hive dump by injected process
Severity: High

## Variation 3: Uncommon sensitive registry hive dump by reg.exe lolbin process which was executed by rare causality process

Name: Uncommon sensitive registry hive dump by reg.exe lolbin process which was executed by rare causality process
Severity: High

## Variation 4: Uncommon sensitive registry hive dump by reg.exe lolbin process

Name: Uncommon sensitive registry hive dump by reg.exe lolbin process
Severity: Medium
