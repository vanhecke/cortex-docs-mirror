# Enforce TLS for Invited Members
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001936
FType: TLS for Invited Members is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-tls-for-invited-members

## Description

This setting enforces TLS (Transport Layer Security) for email notifications to invited members. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Security' from the left panel and click on 'Security settings'. Navigate to the 'Email Notification Settings' section. Click on the 'Enable' button next to 'Enforce TLS for Invited Members'. Select the suggested value for 'Enforce TLS for Invited Members' button.
