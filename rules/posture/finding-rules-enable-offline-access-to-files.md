# Enable Offline Access to Files
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002808
FType: Offline Access to Files is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-offline-access-to-files

## Description

Controls whether users can see Citrix Content Collaboration content when the device is offline. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Security' option from the extended left panel. Click on 'Configure Device Security'. Navigate to 'Custom'. Select the suggested for 'Enable Offline Access to Files'. Click on the 'Save' button.
