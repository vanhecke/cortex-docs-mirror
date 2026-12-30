# AWS DocumentDB cluster deletion protection is disabled

ID: posture/detection-rules-aws-documentdb-cluster-deletion-protection-is-disabled
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS DocumentDB clusters lacking deletion protection are vulnerable to accidental or malicious deletion, leading to significant data loss. AWS DocumentDB's deletion protection setting controls whether a cluster can be deleted. Disabling this protection removes a crucial safeguard against unintended data loss. An attacker could exploit this misconfiguration to delete a cluster, resulting in data loss and potential service disruption. The impact of this misconfiguration includes complete data loss, significant service downtime, and potential business disruption. Enabling deletion protection is a critical preventative measure that ensures data resilience against accidental or malicious actions. To mitigate this risk, ensure deletion protection is enabled for all production AWS DocumentDB clusters. Regularly review cluster configurations to verify this setting remains enabled. Implement strong access controls and monitor for unauthorized changes to cluster settings.

## Response

Manual steps: Amazon DocumentDB Database Cluster - Manual remediation steps: Sign in to the AWS console Select the region, from the region drop-down, for which the alert is generated Navigate to Amazon DocumentDB Dashboard Select the reported DocumentDB cluster From top right 'Actions' drop down list select 'Enable deletion protection' Schedule the modifications and click on 'Modify cluster'
