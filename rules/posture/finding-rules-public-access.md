# Public access
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATABRICKS_ACCOUNT
FID: 160000873
FType: Public access is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/public-access

## Description

Public access field, which configures public access to the front-end connection (the web application and REST APIs) for your workspace. If set to False (the default), the front-end connection can be accessed only using PrivateLink connectivity and No from the public internet. When public access is disabled, the IP access lists are No supported on the workspace. If set to True, the front-end connection can be accessed either from PrivateLink connectivity or from the public internet. Any IP access lists only limit connections from the public internet but No traffic through the PrivateLink connection. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to Databricks Administration. In the sidebar, click Cloud Resources. Select Workspace. Click Network. In the sidebar, click Private access settings. Click Add private access settings.
