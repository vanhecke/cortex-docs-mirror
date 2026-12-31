# Enhanced security monitoring
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATABRICKS_ACCOUNT
FID: 160000872
FType: Enhanced security monitoring is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enhanced-security-monitoring

## Description

Provides security monitoring capabilities to the workspace. If the compliance security profile is enabled, this setting is permanently enforced. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to Databricks Administration. Click on Workspace. Select Workspace. Click on Security and compliance. Click on Enhanced security monitoring. Click on Enable.
