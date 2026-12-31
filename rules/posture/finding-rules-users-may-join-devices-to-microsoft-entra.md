# Users may join devices to Microsoft Entra
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001315
FType: Users may join devices to Microsoft Entra is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-may-join-devices-to-microsoft-entra

## Description

This setting enables users to select the users who can register their devices as Microsoft Entra joined devices. Recommended Value: Should be equal to [ Selected ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Microsoft Entra ID' under 'Azure Services'. Click on 'Devices' from left menu. Click on 'Device settings' from left menu. Toggle the 'Users may join devices to Microsoft Entra' to suggested value. Click on save button.
