# Suspicious platform credential registered in Entra

ID: analytics/suspicious-platform-credential-registered-in-entra
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Credentials (T1098.001), Modify Authentication Process (T1556)
Tactics: Persistence (TA0003)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A platform credential with an abnormal AAGuid or attestation value was registered to a device in Entra.

## Goal

An adversary would try to register a platform credential to maintain persistent access to the account.

## Response

Confirm whether the user legitimately registered a new platform credential on a new device. Review the source IP and ASN of the registration for anomalies. Check for other suspicious activity around the registration time (device registration, sign-ins, MFA changes).

## Variation 1: Suspicious platform credential registered in Entra with an unknown authenticator type

Name: Suspicious platform credential registered in Entra with an unknown authenticator type
Severity: Low

## Variation 2: Suspicious platform credential registered in Entra from a risky IP address

Name: Suspicious platform credential registered in Entra from a risky IP address
Severity: Low
