# Minimum password age
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_ONE_ORGANIZATION
FID: 160002944
FType: Minimum password age is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/minimum-password-age-zoho-one-organization-ec4b976f-f8e2-40c2-b4c9-65722f6b3159

## Description

Restrict users from frequently changing passwords by making them wait between two password resets. Recommended Value: Should be one of these values: [ 1 day ], [ 2 days ], [ 6 days ], [ 20 days ], [ 30 days ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of the 'Configure Settings' in the upper right corner. Click on 'Security' from the extended left panel. Click on 'Getting started' under the 'Security Policies' tab. Click on 'Default Policy' & the side dashboard will open. Click on the 'Password Policy' tab. Click on the 'Setup' button. Navigate to the 'Minimum password age' section. Select the suggested value for the 'Minimum password age' dropdown. Click on the 'Update Policy' button.
