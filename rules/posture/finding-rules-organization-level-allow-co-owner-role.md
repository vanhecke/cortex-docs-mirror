# Organization level: Allow Co-owner role
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001270
FType: Allow Co-owner role is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-allow-co-owner-role

## Description

The Co-owner role enhances collaboration by allowing board owners to delegate responsibilities for preparing and facilitating work on a board, whether for live or asynchronous sessions. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Navigate to the 'Sharing' section under Security settings. Scroll down to the 'Roles and permissions' section. Toggle the 'Allow Co-owner role' option as per the suggested value.
