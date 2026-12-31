# Conditional Policies: Settings: Device Certificates
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002709
FType: Settings: Device Certificates is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/conditional-policies-settings-device-certificates

## Description

Device Certificates allow authentication mechanisms to recognize if login requests are coming from JumpCloud managed devices. Can be managed by toggle button. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Conditional Policies' tab from the left navbar. Navigate to 'Settings' tab. Navigate to the 'Device Certificates' section. Update the 'Global Certificate Distribution' toggle as the recommended value. Click 'Save' button.
