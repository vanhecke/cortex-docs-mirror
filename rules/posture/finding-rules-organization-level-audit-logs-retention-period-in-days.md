# Organization level: Audit logs retention period in days
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001288
FType: Audit logs retention period in days is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-audit-logs-retention-period-in-days

## Description

This setting allow users to how long they want to store Audit logs. Recommended Value: Should be equal to [ 365 days ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Navigate to the 'Audit logs' section under Security settings. Navigate to the 'Settings' section. Select the option for 'Audit logs' as per the suggested value.
