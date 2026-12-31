# Password Manager: Export Data
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002710
FType: Export Data is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-manager-export-data

## Description

When enabled, users will see Export Data in their Desktop App Settings and be able to export their Password Manager data as a CSV file. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Password Manager' tab from the left navbar. Navigate to 'Settings' tab. Update the 'Export Data' toggle as the recommended value. Click 'Save' button.
