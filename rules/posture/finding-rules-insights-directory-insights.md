# Insights: Directory Insights
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002704
FType: Directory Insights is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/insights-directory-insights

## Description

Directory Insights provides centralized data on user and directory activity so you can audit, report on, and investigate events across users, devices, and resources in JumpCloud. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Features' tab. Navigate to the 'Insights' section. Update the 'Directory Insights On' as the recommended value. Click 'Save' button.
