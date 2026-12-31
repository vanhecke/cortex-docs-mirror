# Let users add new guests to the organization
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001409
FType: Let users add new guests to the organization is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/let-users-add-new-guests-to-the-organization

## Description

When this setting is selected, all users can add people outside the organization as guests, so they appear on the Guest users page. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Microsoft 365 admin center using this url - https://admin.microsoft.com/. Navigate to settings page from left panel. Click on 'org settings', Click on the 'Sharing' under the Security & privacy nav tab. Select suggested value 'Let users add new guests to the organization' Checkbox. Click on 'Save'.
