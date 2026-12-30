# Okta User Session Impersonation

ID: analytics/okta-user-session-impersonation
Severity: Informational
Type: analytics_bioc
MITRE: Trusted Relationship (T1199)
Tactics: Initial Access (TA0001)
Data sources: Okta Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics

A user has initiated a session impersonation in Okta.

## Goal

An attacker's goal is to gain unauthorized access to sensitive information or perform malicious actions on behalf of the impersonated user.

## Response

Ensure the user is authorized to impersonate a user session. Review any activities that occurred during the impersonation session. Look for any activities related to the impersonated user's account during and after the impersonation event.

## Variation 1: Okta User Session Impersonation with suspicious characteristics

Name: Okta User Session Impersonation with suspicious characteristics
Severity: Low
Description: A user has initiated a session impersonation with suspicious characteristics in Okta.
