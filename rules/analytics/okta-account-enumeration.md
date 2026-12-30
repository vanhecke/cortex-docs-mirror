# Okta account enumeration

ID: analytics/okta-account-enumeration
Severity: Informational
Type: analytics
MITRE: Account Discovery (T1087), Brute Force (T1110)
Tactics: Discovery (TA0007), Credential Access (TA0006)
Data sources: Okta
Modules: Identity Threat Module, SaaS Threat Detection

Multiple distinct Okta accounts enumerated from the same source IP in a short period of time. This may indicate that an attacker is enumerating valid Okta accounts.

## Goal

An adversary may enumerate valid Okta accounts in the organization, which can aid in follow-on behavior such as password spraying, spear-phishing or brute force attacks.

## Response

Review the source IP and determine whether it is associated with legitimate users or known infrastructure. Investigate whether any of the enumerated users had a successful authentication from this IP. Check if the source IP is associated with an anonymized proxy or a rare country for the organization.

## Variation 1: Okta account enumeration from a risky IP

Name: Okta account enumeration from a risky IP
Severity: Medium
Description: Multiple distinct Okta accounts experienced failed authentication attempts from a source IP flagged as risky (SPUR anonymous tunnel / known proxy/VPN operator, or an authentication from a country or ASN never seen in the organization), and at least one successful authentication. The combination of risky infrastructure with high-volume / partially successful enumeration is a strong indicator of a deliberate credential discovery attack.

## Variation 2: Suspicious Okta account enumeration

Name: Suspicious Okta account enumeration
Severity: Low
Description: The enumeration was followed by at least one successful authentication. This may indicate a credential discovery or successful guessing attempt.
