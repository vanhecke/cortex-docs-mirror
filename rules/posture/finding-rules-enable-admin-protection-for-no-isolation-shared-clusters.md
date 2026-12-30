# Enable Admin Protection for "No Isolation Shared" Clusters

ID: posture/finding-rules-enable-admin-protection-for-no-isolation-shared-clusters
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enabling admin protection prevents automatic generation of Databricks API credentials for Databricks admins on "No Isolation Shared" clusters. Noe that enabling admin protection may prevent some workloads from being run as an admin user on "No Isolation Shared" clusters Enable Admin Protection for “No Isolation Shared” Clusters, click the setting to enable or disable this feature. If the feature is enabled, Databricks prevents automatic generation of Databricks API internal credentials for Databricks workspace admins on No Isolation Shared clusters. Changes may take up to two minutes to take effect on all workspaces. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to Databricks Administration. In the sidebar, click on Settings. Click the Feature enablement tab. Under Enable Admin Protection for "No Isolation Shared" Clusters, click the setting to enable this feature.
