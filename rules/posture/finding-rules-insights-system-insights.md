# Insights: System Insights
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002705
FType: System Insights is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/insights-system-insights

## Description

System Insights provides fleet-wide inventory, security, and configuration intelligence. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Features' tab. Navigate to the 'Insights' section. Update the 'System Insights On' toggle as the recommended value. Click 'Save' button.
