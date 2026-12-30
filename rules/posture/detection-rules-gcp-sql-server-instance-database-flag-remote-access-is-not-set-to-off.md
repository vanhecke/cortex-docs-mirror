# GCP SQL server instance database flag remote access is not set to off

ID: posture/detection-rules-gcp-sql-server-instance-database-flag-remote-access-is-not-set-to-off
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GCP SQL Server instances with database flag 'remote access' enabled allow stored procedure execution from remote servers, posing a significant security risk. The 'remote access' setting in GCP SQL Server instances controls whether stored procedures can be executed remotely. Enabling this setting exposes the database to potential attacks, including denial-of-service (DoS) attacks where attackers overload the server by offloading query processing. Untrusted IPs can exploit this misconfiguration to execute malicious code or gain unauthorized access. A successful attack could lead to data breaches, service disruptions, and significant financial losses. Disabling 'remote access' ensures only authorized internal connections can execute stored procedures, significantly reducing the attack surface and protecting sensitive data. To mitigate this risk, explicitly disable the 'remote access' flag for all GCP SQL Server instances. Implement strong authentication and authorization mechanisms to further protect the database.

## Response

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: Log in to GCP console Navigate SQL Instances page Click on reported SQL server instance Click on EDIT If the flag has not been set on the instance, Under 'Customize your instance' section, go to 'Flags and parameters', click on 'ADD FLAG' in 'New database flag' section, choose the flag 'remote access' from the drop-down menu and set the value as 'off' OR If the flag has been set to other than off, Under 'Flags and parameters', choose the flag 'remote access' and set the value as 'off' Click on DONE Click on SAVE
