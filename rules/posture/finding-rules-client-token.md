# Client Token
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000236
FType: Client Token management is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/client-token

## Description

Client tokens are used to send events and logs from your user’s web and mobile applications. Deleting a client token that is linked to a RUM Application will cause your RUM Application to stop reporting. Recommended Value: Less than [ 5 ]

## Remediation

Remediation Instructions: Navigate to Organization settings, then click the API keys or Client Tokens tab. Click the New Key or New Client Token button, depending on which you’re creating. Enter a name for your key or token. Click Create API key or Create Client Token.
