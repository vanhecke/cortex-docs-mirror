# Okta User Session Impersonation
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Trusted Relationship (T1199)
ReqData: Okta Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/okta-user-session-impersonation

## Description

A user has initiated a session impersonation in Okta.

## Attacker's goals

An attacker's goal is to gain unauthorized access to sensitive information or perform malicious actions on behalf of the impersonated user.

## Investigative actions

Ensure the user is authorized to impersonate a user session. Review any activities that occurred during the impersonation session. Look for any activities related to the impersonated user's account during and after the impersonation event.

## Variations (fields that differ from the rule above)

### Okta User Session Impersonation with suspicious characteristics
Sev: Low

**Description:**
A user has initiated a session impersonation with suspicious characteristics in Okta.
