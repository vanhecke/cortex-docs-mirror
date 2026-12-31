# Access to apps is revoked quickly upon a change in employment or role to prevent unauthorized access
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT; SHOPIFY_INSTANCE
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/access-to-apps-is-revoked-quickly-upon-a-change-in-employment-or-role-to-prevent-unauthorized-access

## Description

To prevent unauthorized access and potential data leaks, ensure that you are revoking accounts for users who are no longer with the company or for users who have changed roles and no longer need access to the apps or app functions provisioned to them. Malicious activity inside the system is more difficult to detect when conducted from an active account, putting your sensitive and private data at risk.

## Remediation

Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Remove unsecure SID history attributes from entities, Please follow steps below to remediate violation for : Disable 'Anonymous enumeration of SAM accounts', Please follow steps below to remediate violation for : Block OneDrive for Business sync from unmanaged devices Shopify: Shopify Instance - Please follow steps below to remediate violation for : Apps with Access to Payment Data
