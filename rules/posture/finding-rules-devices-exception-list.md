# Devices exception list
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000911
FType: Top-level content management is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/devices-exception-list

## Description

Which members should be able to use as many devices as they want to connect to Dropbox?. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Device approvals' option under 'Devices' section. Select suggested value for 'Exception list' dropdown. Click on 'Save' button.
