# Backup Compliance Policy
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MONGODB_ATLAS_ORGANIZATION
FID: 160001309
FType: Backup Compliance Policy is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/backup-compliance-policy

## Description

Prevent any user, regardless of role, from modifying or deleting specific cluster configurations and backups. If you have strict data protection requirements, you can enable a Backup Compliance Policy to protect your backup data. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. From 'Organization Overview', navigate to 'Projects'. Click on any 'Project Name'. Navigate to 'Project Settings' from the gear icon from the top left side panel. Change 'Backup Compliance Policy' as per suggested value.
