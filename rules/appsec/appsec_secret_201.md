# Jira basic authentication credentials detected in code
RuleID: APPSEC_SECRET_201
Sev: MEDIUM
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-201

## Impact

Jira Basic Authentication Credentials (username/password or API token) grant access via Basic Authentication. Exposure allows an attacker to gain unauthorized access to sensitive project data, issue tracking information, user lists, and source code links contained within Jira.

## How to Fix

[shared B0250]
