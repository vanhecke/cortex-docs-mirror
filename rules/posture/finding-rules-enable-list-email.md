# Enable List Email
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000180
FType: List Email is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-list-email

## Description

Indicates whether Salesforce logs sent list emails as activities. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From Setup, enter Permission Sets in the Quick Find box, and select Permission Sets. Click one of the standard permission sets. Scroll to the Systems section and click System Permissions. On the System Permissions page, click Edit. Select Allow sending of List Emails, and click Save.
