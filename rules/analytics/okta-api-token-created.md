# Okta API Token Created

ID: analytics/okta-api-token-created
Severity: Informational
Type: analytics_bioc
MITRE: Access Token Manipulation: Make and Impersonate Token (T1134.003), Command and Scripting Interpreter: Cloud API (T1059.009), Account Manipulation: Additional Cloud Credentials (T1098.001)
Tactics: Privilege Escalation (TA0004), Execution (TA0002), Persistence (TA0003)
Data sources: Okta Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics

A user created a new API token in Okta.

## Goal

An attacker's goal is to gain unauthorized access, compromise user accounts, and perform malicious actions within an organization's systems, potentially leading to data breaches, account takeovers, and the escalation of privileges.

## Response

Review the actions taken by the user that created the token. Follow the operations made using this API token by the ID token. Contact the user who created the API token and ensure that the API token is needed.

## Variation 1: An Okta API token was generated with suspicious characteristics

Name: An Okta API token was generated with suspicious characteristics
Severity: Low
Description: A user created a new API token in Okta with suspicious conditions.
