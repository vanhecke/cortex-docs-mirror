# SOAP Request Strict Security
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001748
FType: SOAP Request Strict Security is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/soap-request-strict-security

## Description

Enforces web service security through a combination of basic authentication challenge/response over HTTP protocols, and system level access controls in the Contextual security plugin. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to 'System Security' from the home page, then click 'High Security Properties' Select the suggested value from the 'Enforce strict security on incoming SOAP requests.' check box. Click the 'Save' button at the bottom of the section.
