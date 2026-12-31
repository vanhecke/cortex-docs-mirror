# Enable Lightning Login
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000169
FType: Lightning Login is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-lightning-login

## Description

If enabled (true), users can use Lightning Login (Salesforce Authenticator) to log in instead of a password. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. Set the suggested value for the 'Allow Lightning Login' check box. Click 'save' at the bottom of the page.
