# Enable Admin Protection for "No Isolation Shared" Clusters
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATABRICKS_ACCOUNT
FID: 160000879
FType: Admin Protection for "No Isolation Shared" Clusters is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-admin-protection-for-no-isolation-shared-clusters

## Description

Enabling admin protection prevents automatic generation of Databricks API credentials for Databricks admins on "No Isolation Shared" clusters. Noe that enabling admin protection may prevent some workloads from being run as an admin user on "No Isolation Shared" clusters Enable Admin Protection for “No Isolation Shared” Clusters, click the setting to enable or disable this feature. If the feature is enabled, Databricks prevents automatic generation of Databricks API internal credentials for Databricks workspace admins on No Isolation Shared clusters. Changes may take up to two minutes to take effect on all workspaces. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to Databricks Administration. In the sidebar, click on Settings. Click the Feature enablement tab. Under Enable Admin Protection for "No Isolation Shared" Clusters, click the setting to enable this feature.
