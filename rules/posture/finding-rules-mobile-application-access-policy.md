# Mobile Application Access Policy
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002844
FType: Mobile Application Access Policy is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mobile-application-access-policy

## Description

This policy allows for to restriction of the mobile app access to mobile device-managed apps or completely blocks mobile app access. Recommended Value: Should be equal to [ Company users can only access their accounts using Syncplicity mobile device managed apps ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Mobile Apps' section under policies. Click on 'Access Restrictions' to expand. Navigate to the 'Mobile Application Access Policy'. Select the suggested value from the options listed. Click on the 'Save' button.
