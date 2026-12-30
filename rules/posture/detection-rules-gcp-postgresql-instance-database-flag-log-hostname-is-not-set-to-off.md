# GCP PostgreSQL instance database flag log_hostname is not set to off

ID: posture/detection-rules-gcp-postgresql-instance-database-flag-log-hostname-is-not-set-to-off
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

PostgreSQL database instances with 'log_hostname' not set to 'off' pose a significant security risk by exposing client hostnames in database logs. The 'log_hostname' flag in Google Cloud Platform (GCP) PostgreSQL instances controls whether client hostnames are logged alongside database activity. Leaving this setting enabled exposes sensitive information such as client IP addresses and hostnames in the database logs. This information can aid attackers in reconnaissance, enabling them to map internal networks and identify potential targets for further attacks. Untrusted IPs accessing the database would be easily identifiable, potentially leading to data breaches or unauthorized access. A misconfiguration allowing 'log_hostname' logging creates an unnecessary risk of data exposure and potential security breaches. Disabling this flag minimizes the surface area for attacks and protects sensitive client information. It also improves database performance by eliminating the overhead of DNS lookups for each logged statement. To remediate this, ensure that the 'log_hostname' parameter is explicitly set to 'off' for all GCP PostgreSQL instances. Regular audits of database configurations should be performed to ensure this setting remains disabled and prevent unintended re-enabling. Implement strong access controls, limiting access to the database to only authorized users and IPs.

## Response

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: Log in to GCP console Navigate SQL Instances page Click on reported PostgreSQL instance Click EDIT If the flag has not been set on the instance, Under 'Customize your instance', click on 'ADD FLAG' in 'Flags' section, choose the flag 'log_hostname' from the drop-down menu and set the value as 'off' OR If the flag has been set to other than off, Under 'Customize your instance', In 'Flags' section choose the flag 'log_hostname' and set the value as 'off' Click on 'DONE' and then 'SAVE'
