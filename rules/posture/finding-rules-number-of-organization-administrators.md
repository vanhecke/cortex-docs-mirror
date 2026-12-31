# Number Of Organization Administrators
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MULESOFT_ORGANIZATION
FID: 160002756
FType: Number Of Organization Administrators is not reviewed
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/number-of-organization-administrators

## Description

Total Numbetr of Organization's Administrators for this Organization. Recommended Value: At most [ 5 ]

## Remediation

Remediation Instructions: Sign in to Anypoint Platform using an account that has the Organization Administrator permission. In the navigation bar or the main Anypoint Platform page, click Access Management. In the Access Management navigation menu, click Users. Click the more actions menu (…​) in the user’s row, and select Manage User. Click on Permissions under Users section. Click on Add Permissions button. Inside Access Management, Checked Organization Administrator option. Click Next and Select Business Group Click on Add Permissions
