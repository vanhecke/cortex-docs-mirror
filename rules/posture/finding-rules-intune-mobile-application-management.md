# Intune mobile application management
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000745
FType: Intune mobile application management is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/intune-mobile-application-management

## Description

This setting prevents people with iOS devices from accessing content via Box for Enterprise Mobility Management (EMM) in conjunction with mobile device management (MDM) protections. This setting does not affect the Box app. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Mobile' under the navigation tab. Navigate to the 'User Permissions for Box Mobile Application' section. Toggle the 'Intune Mobile Application Management' to the suggested value. Click on the 'Save' button.
