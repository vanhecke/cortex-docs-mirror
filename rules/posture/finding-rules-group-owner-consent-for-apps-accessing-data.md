# Group owner consent for apps accessing data
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001314
FType: Group owner consent for apps accessing data is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/group-owner-consent-for-apps-accessing-data

## Description

This setting will configure whether group owners are allowed to consent for applications to access user's organization's data for the groups they own. Recommended Value: Should be equal to [ Do not allow group owner consent ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Microsoft Entra ID' under 'Azure Services'. Click on 'Enterprise applications' from left menu. Click on 'Consent and permissions' under 'security' section from left menu. Select the suggested value for 'Group owner consent for apps accessing data'. Click on save button.
