# Guest invite restrictions
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001322
FType: Guest invite restrictions is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/guest-invite-restrictions

## Description

This setting controls who can invite guests to your directory to collaborate on resources secured by your company, such as SharePoint sites or Azure resources. Recommended Value: Should be equal to [ Only users assigned to specific admin roles can invite guest users ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->Users->User Settings from left panel. Navigate to External users. Navigate to Guest invite settings. Click on "Manage external collaboration settings". Select radio option "Only users assigned to specific admin roles can invite guest users" under"Guest invite restrictions". Click on "Save".
