# Database Auditing
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MONGODB_ATLAS_ORGANIZATION
FID: 160001296
FType: Database Auditing is disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/database-auditing

## Description

Database auditing allows users to customize log downloads with other users, groups, and actions to audit. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. Navigate to 'Projects'. Click on any 'Project Name'. Navigate to 'Database & Network Access' under the 'Security' section from the left side panel. Navigate to 'Advanced' from the new left side panel of 'Database & Network Access'. Toggle the 'Database Auditing' to the suggested value. Click on 'Save'.
