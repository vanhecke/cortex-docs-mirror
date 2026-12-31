# Network access
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATABRICKS_ACCOUNT
FID: 160000875
FType: Network access is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/network-access

## Description

Configures network access mode. If you choose Full access, outbound internet access remains unrestricted. If you choose restricted access - Outbound access is limited to specified destinations. If any are not restricted access and enforced the setting will fail. Recommended Value: Should be equal to [ RESTRICTED_ACCESS (ENFORCED) ]

## Remediation

Remediation Instructions: Login to Databricks Administration. In the sidebar, click Cloud Resources. Click Network. Create new network policy. Choose a network access mode for all policies.
