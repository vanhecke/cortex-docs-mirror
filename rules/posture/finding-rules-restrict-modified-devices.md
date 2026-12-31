# Restrict Modified Devices
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002810
FType: Modified Devices is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/restrict-modified-devices

## Description

Enabling this restricts users from being able to use Citrix Files on a jailbroken device. Citrix cannot thoroughly troubleshoot issues encountered by users that have chosen to jailbreak their devices. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Security' option from the extended left panel. Click on 'Configure Device Security'. Navigate to 'Custom'. Select the suggested for 'Restrict Modified Devices'. Click on the 'Save' button.
