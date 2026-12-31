# BitLocker key retrieval
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Abuse Elevation Control Mechanism (T1548)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/bitlocker-key-retrieval

## Description

An identity retrieved a BitLocker Key.

## Attacker's goals

BitLocker keys are used for mitigating unauthorized data access on lost or stolen computers by encrypting all user files and system files on the operating system drive. An attacker that retrieves this key, can potentially access the data that should be encrypted.

## Investigative actions

Check what key was retrieved. Check for a possible compromised device. Check whether the user is permitted to perform such actions.
