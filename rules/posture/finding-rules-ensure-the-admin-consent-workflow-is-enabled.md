# Ensure the admin consent workflow is enabled
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000279
FType: Ensure the admin consent workflow is is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-the-admin-consent-workflow-is-enabled

## Description

This workflow should be enabled to ensure users have their apps verified prior to installation. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Microsoft 365 Admin Center, Select Admin Centers, and Microsoft Entra ID. Select Enterprise applications from the Azure Navigation pane. Under Security select Consent and permissions. Under Manage select Admin consent settings and set Users can request admin consent to apps they are unable to consent to Yes. Under the Reviewers choose the Roles, Groups that you would like to review user generated app consent requests. Select Save at the top of the window.
