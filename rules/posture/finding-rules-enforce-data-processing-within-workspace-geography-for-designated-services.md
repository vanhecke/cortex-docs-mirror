# Enforce data processing within workspace Geography for Designated Services
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATABRICKS_ACCOUNT
FID: 160000880
FType: Data processing within workspace Geography for Designated Services is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-data-processing-within-workspace-geography-for-designated-services

## Description

Prevent Designated Services, such as the Databricks Assistant, from processing data with models served outside of the workspace geographical region. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to Databricks Administration. Click on Workspace. Select Workspace. Click on Security and compliance. Enable Enforce data processing within workspace Geography for Designated Services.
