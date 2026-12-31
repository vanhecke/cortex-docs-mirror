# Allow bring your own device (BYOD)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WEBEX_ORGANIZATION
FID: 160002134
FType: Allow bring your own device (BYOD) is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-bring-your-own-device-byod

## Description

This setting will enhance security by locking corporate devices so that users must authenticate to join or host meetings and configuring a token ID on the company's corporate devices. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Management' section from the left panel. Click on the 'Organization Settings'. Navigate to the 'Allow bring your own device (BYOD)' section. Toggle the 'Bring your own device (BYOD)' to the suggested value.
