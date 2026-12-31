# Airtable API Key v1 detected in code
RuleID: APPSEC_SECRET_333
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-333

## Impact

The Airtable API Key v1 provides broad access to Airtable bases. Exposure is a High Risk because Airtable is often used as a "Shadow IT" database for CRMs or employee directories; attackers can scrape or corrupt entire tables of sensitive business logic.

## How to Fix

[shared B0251]
