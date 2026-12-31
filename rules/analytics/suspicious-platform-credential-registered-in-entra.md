# Suspicious platform credential registered in Entra
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation: Additional Cloud Credentials (T1098.001); Modify Authentication Process (T1556)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-platform-credential-registered-in-entra

## Description

A platform credential with an abnormal AAGuid or attestation value was registered to a device in Entra.

## Attacker's goals

An adversary would try to register a platform credential to maintain persistent access to the account.

## Investigative actions

Confirm whether the user legitimately registered a new platform credential on a new device. Review the source IP and ASN of the registration for anomalies. Check for other suspicious activity around the registration time (device registration, sign-ins, MFA changes).

## Variations (fields that differ from the rule above)

### Suspicious platform credential registered in Entra with an unknown authenticator type
Sev: Low

### Suspicious platform credential registered in Entra from a risky IP address
Sev: Low
