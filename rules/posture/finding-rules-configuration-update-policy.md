# Configuration Update Policy
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002842
FType: Configuration Update Policy is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/configuration-update-policy

## Description

This policy is used to manage the auto-update of the Windows desktop client and Outlook Windows Add-in, but not the Mac desktop client or Outlook Add-in for Office 365. Recommended Value: Should be equal to [ All Syncplicity updates are automatically installed ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Desktop Clients & Add-ins' section under policies. Click on the 'Configuration' to expand. Navigate to the 'Update Policy'. Select the suggested value from the options listed. Click on the 'Save' button.
