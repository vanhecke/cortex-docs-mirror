# Application settings
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000743
FType: Application settings is not properly configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/application-settings

## Description

This setting allows to user to limit the number of devices to which your managed users can pin the Box application, select a number from Devices Per User drop down. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Device Trust' under the navigation tab. Navigate to the 'Application Settings'. Toggle the 'Enable device pinning' to the suggested value. Click on the 'Save' button.
