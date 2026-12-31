# Password Expiry
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: INFORMATICA_ADDRESS_ORGANIZATION
FID: 160003039
FType: Password Reuse is misconfigured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-expiry-informatica-address-organization-69cba454-64f2-43d2-b08b-2e842e2f137d

## Description

This setting is used to set password expiry. When the password expires, the system will prompt a user to change the password upon the next login. Recommended Value: At most [ 90 ]

## Remediation

Remediation Instructions: Login into the Application. Click on 'Administrator' on the 'My Services' page. Click on the 'Organization Settings' menu. Navigate to the 'Authentication' section. Select the suggested value from the dropdown list for 'Password Expires'. Click on the 'Save' button in the upper right corner.
