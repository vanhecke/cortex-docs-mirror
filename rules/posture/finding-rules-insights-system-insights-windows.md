# Insights: System Insights: Windows
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002707
FType: System Insights: Windows is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/insights-system-insights-windows

## Description

System Insights provides fleet-wide inventory, security, and configuration intelligence. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Features' tab. Navigate to the 'Insights' section. Navigate to 'System Insights On' section. Update the 'Windows' checkbox as the recommended value. Click 'Save' button.
