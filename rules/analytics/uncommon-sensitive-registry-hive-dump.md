# Uncommon sensitive registry hive dump
Sev: Low
Tactic: Credential Access (TA0006)
Tech: OS Credential Dumping (T1003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-sensitive-registry-hive-dump

## Description

A sensitive registry hive was extracted, which is used for accessing credentials.

## Attacker's goals

Adversary may attempt to extract credentials from the Windows Registry Credentials can then be used to perform lateral movement and access restricted information.

## Investigative actions

Investigate the process that tried to access the registry hive. Investigate the actions of the user for which his credentials were stored in the registry hive.

## Variations (fields that differ from the rule above)

### Uncommon sensitive registry hive dump by unsigned and rare process
Sev: High

### Uncommon sensitive registry hive dump by injected process
Sev: High

### Uncommon sensitive registry hive dump by reg.exe lolbin process which was executed by rare causality process
Sev: High

### Uncommon sensitive registry hive dump by reg.exe lolbin process
Sev: Medium
