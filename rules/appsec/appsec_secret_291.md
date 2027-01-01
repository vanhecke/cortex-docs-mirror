# CircleCI Project Token detected in code
RuleID: APPSEC_SECRET_291
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-291

## Impact

The CircleCI Project Token is an API token used for programmatic interaction with a CI/CD project, typically for triggering builds or managing environment variables. Exposure allows an attacker to bypass secret masking, exfiltrate other sensitive CI/CD credentials, or trigger unauthorized builds that deploy malicious code. This poses a Critical Risk to the software supply chain.

## How to Fix

[shared B0246]
