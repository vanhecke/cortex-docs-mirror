# Organization level: SIEM
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001278
FType: SIEM is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-siem

## Description

Connect your Security Information and Event Management solution to aggregate and analyze audit logs from your Miro account. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Apps and integrations' from the left-hand menu. Navigate to the 'Enterprise integrations' section under Apps and integrations. Scroll down to the 'SIEM' section. Toggle the 'SIEM' option as per the suggested value.
