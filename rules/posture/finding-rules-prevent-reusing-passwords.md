# Prevent reusing passwords
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000714
FType: Reusing passwords is not prevented
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/prevent-reusing-passwords

## Description

The setting prevents users from reusing passwords for the set amount of times. Recommended Value: At least [ 5 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Security' under the navigation tab. Navigate to the 'Password requirements' section. Enable the 'Prevent reusing passwords' checkbox. Select the suggested value from dropdown. Click on the 'Save' button.
