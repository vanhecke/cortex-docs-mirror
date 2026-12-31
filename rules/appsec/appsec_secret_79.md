# GCP Service Account Auth Key detected in code
RuleID: APPSEC_SECRET_79
Sev: HIGH
Cat: Cloud Service Provider Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-79

## Impact

A GCP Service Account Auth Key grants authentication credentials for a service account. Exposure is a Critical Risk allowing an attacker to impersonate the service account and gain unauthorized access and management of cloud resources, leading to data breaches and financial impact.

## How to Fix

[shared B0254]
