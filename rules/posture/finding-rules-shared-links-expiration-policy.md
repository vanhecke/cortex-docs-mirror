# Shared Links Expiration Policy
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002833
FType: Shared Links Expiration Policy is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/shared-links-expiration-policy

## Description

This policy is used to set the number of days after which all shared links will automatically expire. Recommended Value: Should be equal to [ Shared Links expire in days ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Security' section under Policies. Click on 'File Sharing' to expand. Navigate to the 'Shared Links Expiration Policy'. Select the 'Shared Links expire in days' option. Enter the number of days into the text field. Click on the 'Save' button.
