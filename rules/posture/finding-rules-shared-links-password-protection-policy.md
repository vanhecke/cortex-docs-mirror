# Shared Links Password Protection Policy
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002835
FType: Shared Links Password Protection Policy is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/shared-links-password-protection-policy

## Description

Enabling this policy requires specifying a password of a minimum character length that will be required before downloading the file using a shared link. Recommended Value: Should be equal to [ Require users to create passwords for all shared links ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Security' section under policies. Click on 'File Sharing' to expand. Navigate to the 'Shared Links Password Protection Policy'. Select the 'Require users to create passwords for all shared links' from the options listed. Enter the number of days into the 'Specify the minimum number of characters' text field. Click on the 'Save' button.
