# API keys
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000235
FType: API keys management is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/api-keys

## Description

Application keys, in conjunction with your organization’s API key, give users access to Datadog’s programmatic API. Application keys are associated with the user account that created them and by default have the permissions and scopes of the user who created them. Recommended Value: Less than [ 5 ]

## Remediation

Remediation Instructions: Navigate to Organization settings, then click the API keys or Client Tokens tab. Click the New Key or New Client Token button, depending on which you’re creating. Enter a name for your key or token. Click Create API key or Create Client Token.
