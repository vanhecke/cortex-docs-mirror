# Number of Objects with Default External Access Set to Public
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000102
FType: Number of Objects with Default External Access Set to Public is not reviewed
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/number-of-objects-with-default-external-access-set-to-public

## Description

Number of Objects with Default External Access Set to Public. Recommended Value: Should be equal to [ 0 ]

## Remediation

Remediation Instructions: From the Setup page search 'Sharing Settings' in the quick find box and go to it. Select edit from top of page and change any objects with their default external access set to public to private. Click 'save' from the top of bottom of the table.
