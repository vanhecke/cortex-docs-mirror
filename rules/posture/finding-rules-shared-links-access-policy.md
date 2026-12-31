# Shared Links Access Policy
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002832
FType: Shared Links Access Policy is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/shared-links-access-policy

## Description

This policy allows restricted access to files available via shared links. By default, there are no restrictions to downloading a file using a shared link that was given. Recommended Value: Should be equal to [ Only users in your company account can access shared links ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Security' section under policies. Click on 'File Sharing' to expand. Navigate to the 'Shared Links Access Policy'. Select the suggested value from the options listed. Click on the 'Save' button.
