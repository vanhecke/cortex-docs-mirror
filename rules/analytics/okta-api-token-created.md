# Okta API Token Created
Sev: Informational
Tactic: Privilege Escalation (TA0004); Execution (TA0002); Persistence (TA0003)
Tech: Access Token Manipulation: Make and Impersonate Token (T1134.003); Command and Scripting Interpreter: Cloud API (T1059.009); Account Manipulation: Additional Cloud Credentials (T1098.001)
ReqData: Okta Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/okta-api-token-created

## Description

A user created a new API token in Okta.

## Attacker's goals

An attacker's goal is to gain unauthorized access, compromise user accounts, and perform malicious actions within an organization's systems, potentially leading to data breaches, account takeovers, and the escalation of privileges.

## Investigative actions

Review the actions taken by the user that created the token. Follow the operations made using this API token by the ID token. Contact the user who created the API token and ensure that the API token is needed.

## Variations (fields that differ from the rule above)

### An Okta API token was generated with suspicious characteristics
Sev: Low

**Description:**
A user created a new API token in Okta with suspicious conditions.
