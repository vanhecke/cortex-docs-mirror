# Enable IP restrictions for Zendesk
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000436
FType: IP restrictions for Zendesk is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-ip-restrictions-for-zendesk

## Description

Implement IP restrictions in Zendesk to control access based on approved IP addresses. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To set IP restrictions In Admin Center, click Account in the sidebar, then select Security > Advanced. On the IP Restrictions tab, select Enabled, then enter the Allowed IP Ranges you want to restrict. Click Save. For more information, see Restricting access to Zendesk Support using IP restrictions.
