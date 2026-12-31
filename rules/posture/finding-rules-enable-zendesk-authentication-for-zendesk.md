# Enable Zendesk authentication for Zendesk
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000440
FType: Zendesk authentication for Zendesk is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-zendesk-authentication-for-zendesk

## Description

Enable Zendesk authentication to manage access and security within the Zendesk platform. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To enable Zendesk authentication Open Admin Center, click Account in the sidebar, then select Security > Team member authentication. Make sure Zendesk Authentication is selected. Set the password security level High. Click Save.
