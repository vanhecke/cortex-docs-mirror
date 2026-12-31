# Enforce email privacy settings
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000137
FType: Email privacy settings is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-email-privacy-settings

## Description

When using end-user email features, respect the email privacy settings stored in the Individual object. This setting has no effect on the Email Opt Out setting in contacts, leads, and person accounts. To enforce email privacy settings, also turn on Data Protection and Privacy. Privacy settings are enforced regardless of record visibility. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Deliverability' in the quick find box. Set the suggested value for the 'Enforce email privacy settings' check box. Click 'save' at the top of the page.
