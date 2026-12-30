# Okta User Session Context Change from an Uncommon ASN

ID: analytics/okta-user-session-context-change-from-an-uncommon-asn
Severity: Low
Type: analytics_bioc
MITRE: Steal or Forge Authentication Certificates (T1649)
Tactics: Credential Access (TA0006)
Data sources: Okta Audit Log
Modules: Identity Threat Module
Tags: Okta Audit Analytics

An Okta session context alteration event was observed where the calling IP address maps to an Autonomous System Number (ASN) with no significant historical baseline within the organization over the past 30 days.

## Goal

An adversary may reuse hijacked or replayed identity provider session tokens across disparate infrastructure endpoints, which can aid in bypassing location-based access controls and masking anomalous authentication origins while maintaining unauthorized persistent access to the compromised corporate environment.

## Response

Determine whether the authentication aligns with an expected user context change, such as traveling personnel, a newly deployed corporate VPN, or an alternate Internet Service Provider (ISP). Examine contiguous event streams associated with the same identity or session token to identify indicators of token replay, session hijacking, or impossible-travel anomalies. Revoke all concurrent active sessions and force immediate multi-factor re-authentication for the affected identity if the activity cannot be verified as legitimate.

## Variation 1: Okta User Session Context Change from a suspicious IP

Name: Okta User Session Context Change from a suspicious IP
Severity: Medium

## Variation 2: Okta User Session Context Change from first time seen ASN

Name: Okta User Session Context Change from first time seen ASN
Severity: Medium
