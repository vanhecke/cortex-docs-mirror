# Block customers to bypass IP restrictions for Zendesk
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000433
FType: Customers to bypass IP restrictions for Zendesk is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-customers-to-bypass-ip-restrictions-for-zendesk

## Description

Disallow customers from bypassing IP restrictions in Zendesk to enforce network security policies. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To Block customers to bypass IP restrictions In Admin Center, click Account in the sidebar, then select Security > Advanced. In IP Restrictions tab, verify Allowed IP Ranges is Enabled. Verify Allow customers to bypass IP restrictions is not checked. Click Save.
