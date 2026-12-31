# Maximum password age
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_ONE_ORGANIZATION
FID: 160002943
FType: Maximum password age is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/maximum-password-age

## Description

This setting enforces users to change password after a time period. Recommended Value: Should be equal to [ 30 days ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of the 'Configure Settings' in the upper right corner. Click on 'Security' from the extended left panel. Click on 'Getting started' under the 'Security Policies' tab. Click on 'Default Policy' & the side dashboard will open. Click on the 'Password Policy' tab. Click on the 'Setup' button. Navigate to the 'Maximum password age' section. Select the suggested value for the 'Maximum password age' dropdown. Click on the 'Update Policy' button.
