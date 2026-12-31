# AWS MWS Auth Token detected in code
RuleID: APPSEC_SECRET_82
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-82

## Impact

The AWS MWS Auth Token grants access to the Amazon Marketplace Web Service (MWS) API. Exposure allows an attacker to gain unauthorized access to sensitive order, customer, and shipment data, enabling fraud and customer data theft.

## How to Fix

[shared B0254]
