# Network access

ID: posture/finding-rules-network-access
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Configures network access mode. If you choose Full access, outbound internet access remains unrestricted. If you choose restricted access - Outbound access is limited to specified destinations. If any are not restricted access and enforced the setting will fail. Recommended Value: Should be equal to [ RESTRICTED_ACCESS (ENFORCED) ]

## Response

Remediation Instructions: Login to Databricks Administration. In the sidebar, click Cloud Resources. Click Network. Create new network policy. Choose a network access mode for all policies.
