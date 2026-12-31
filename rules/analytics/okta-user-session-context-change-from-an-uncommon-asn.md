# Okta User Session Context Change from an Uncommon ASN
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Steal or Forge Authentication Certificates (T1649)
ReqData: Okta Audit Log
DetMods: Identity Threat Module
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/okta-user-session-context-change-from-an-uncommon-asn

## Description

An Okta session context alteration event was observed where the calling IP address maps to an Autonomous System Number (ASN) with no significant historical baseline within the organization over the past 30 days.

## Attacker's goals

An adversary may reuse hijacked or replayed identity provider session tokens across disparate infrastructure endpoints, which can aid in bypassing location-based access controls and masking anomalous authentication origins while maintaining unauthorized persistent access to the compromised corporate environment.

## Investigative actions

Determine whether the authentication aligns with an expected user context change, such as traveling personnel, a newly deployed corporate VPN, or an alternate Internet Service Provider (ISP). Examine contiguous event streams associated with the same identity or session token to identify indicators of token replay, session hijacking, or impossible-travel anomalies. Revoke all concurrent active sessions and force immediate multi-factor re-authentication for the affected identity if the activity cannot be verified as legitimate.

## Variations (fields that differ from the rule above)

### Okta User Session Context Change from a suspicious IP
Sev: Medium

### Okta User Session Context Change from first time seen ASN
Sev: Medium
