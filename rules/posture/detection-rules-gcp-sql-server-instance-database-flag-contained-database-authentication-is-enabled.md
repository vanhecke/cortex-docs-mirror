# GCP SQL Server instance database flag 'contained database authentication' is enabled

ID: posture/detection-rules-gcp-sql-server-instance-database-flag-contained-database-authentication-is-enabled
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enabling the 'contained database authentication' flag on a Google Cloud Platform (GCP) SQL Server instance presents a significant security risk. This misconfiguration weakens the authentication process, potentially allowing unauthorized access to sensitive data within the database. The 'contained database authentication' flag allows authentication to occur within the database itself, bypassing the instance-level authentication. This means attackers who compromise a database user account can potentially access other databases on the same instance without requiring separate credentials. Successful exploitation could lead to data breaches and unauthorized data modification or exfiltration. A successful attack exploiting this misconfiguration could result in a complete compromise of the GCP SQL Server instance, leading to data loss, regulatory non-compliance, and reputational damage. Disabling this flag enforces a stronger security posture by requiring authentication at the instance level, adding a critical layer of protection. To mitigate this risk, immediately disable the 'contained database authentication' flag for all GCP SQL Server instances. Implement robust access controls, regularly review and update user permissions, and monitor for any suspicious database activity. Regular security assessments and penetration testing can help identify and address further misconfigurations.

## Response

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: Login to GCP Console Navigate to SQL Click on SQL Server instance for which you want to disable the database flag from the list Click 'Edit' Go to 'Flags and Parameters' under 'Configuration options' section Search for the flag 'contained database authentication' and set the value 'off' Click on 'Save'
