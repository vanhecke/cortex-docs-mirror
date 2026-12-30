# BitLocker key retrieval

ID: analytics/bitlocker-key-retrieval
Severity: Informational
Type: analytics_bioc
MITRE: Abuse Elevation Control Mechanism (T1548)
Tactics: Privilege Escalation (TA0004)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An identity retrieved a BitLocker Key.

## Goal

BitLocker keys are used for mitigating unauthorized data access on lost or stolen computers by encrypting all user files and system files on the operating system drive. An attacker that retrieves this key, can potentially access the data that should be encrypted.

## Response

Check what key was retrieved. Check for a possible compromised device. Check whether the user is permitted to perform such actions.
