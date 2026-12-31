# Require email confirmations for email address changes
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000145
FType: Email confirmations for email address changes is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-email-confirmations-for-email-address-changes

## Description

If Require email confirmations for email address changes is enabled (true), when users change their email address, they receive an email at the new address with a link. After they click the link, their new email address takes effect. For orgs created before Winter ‘20, the field isn't enabled by default. For new orgs, this field is always enabled. To disable the field (not recommended), contact Salesforce Customer Support. Available in API version 47.0 and later. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Identity Verification' in the quick find box. Set the suggested value for the 'Require email confirmations for email address changes' check box. Click 'save' at the bottom of the page.
