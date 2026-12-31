# Private Access Level
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATABRICKS_ACCOUNT
FID: 160000874
FType: Private Access Level is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/private-access-level

## Description

Configures private access level to the front-end connection (the web application and REST APIs) for your workspace. Note setting is true when all policies are set to the suggested value and false otherwise. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to Databricks Administration. In the sidebar, click Cloud Resources. Click Network. In the sidebar, click Private access settings. Click Add private access settings.
