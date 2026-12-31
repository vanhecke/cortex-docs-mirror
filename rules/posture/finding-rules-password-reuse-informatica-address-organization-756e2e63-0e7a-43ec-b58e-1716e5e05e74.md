# Password Reuse
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: INFORMATICA_ADDRESS_ORGANIZATION
FID: 160003039
FType: Password Reuse is misconfigured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-reuse-informatica-address-organization-756e2e63-0e7a-43ec-b58e-1716e5e05e74

## Description

Restricts users from reusing the last used password. i.e. restrict the number of re-used passwords. Recommended Value: At least [ 90 ]

## Remediation

Remediation Instructions: Login into the Application. Click on 'Administrator' on the 'My Services' page. Click on 'Organization' in the left side menu. Navigate to the 'Authentication' section. Select the suggested value from the dropdown list for 'Password Reuse'. Click on the 'Save' button in the upper right corner.
