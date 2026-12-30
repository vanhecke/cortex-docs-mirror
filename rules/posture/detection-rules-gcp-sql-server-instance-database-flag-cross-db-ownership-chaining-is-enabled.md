# GCP SQL Server instance database flag 'cross db ownership chaining' is enabled

ID: posture/detection-rules-gcp-sql-server-instance-database-flag-cross-db-ownership-chaining-is-enabled
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GCP SQL Server instances with the 'cross db ownership chaining' flag enabled pose a significant security risk. This misconfiguration allows database users to chain ownership across multiple databases within the same instance, potentially escalating privileges and compromising data integrity. The 'cross db ownership chaining' flag, a setting within a GCP SQL Server instance, controls whether users can transfer ownership across different databases on the same instance. Disabling this flag restricts privilege escalation, preventing attackers from gaining unauthorized access to sensitive data via compromised accounts in less-privileged databases. Enabling it without careful consideration creates a large attack surface. Exploiting this misconfiguration can lead to complete database compromise. Attackers could gain control of highly sensitive databases by leveraging compromised accounts in lower-privileged databases. This significantly increases the impact of a data breach, exposing confidential information and potentially leading to regulatory fines. To mitigate this risk, disable the 'cross db ownership chaining' flag on GCP SQL Server instance unless explicitly required. Regularly review database user permissions and access controls.

## Response

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: Login to GCP Console Navigate to SQL Click on the SQL Server instance for which you want to disable the database flag from the list Click 'Edit' Go to 'Flags and Parameters' under 'Configuration options' section Search for the flag 'cross db ownership chaining' and set the value 'off' Click on 'Save'
