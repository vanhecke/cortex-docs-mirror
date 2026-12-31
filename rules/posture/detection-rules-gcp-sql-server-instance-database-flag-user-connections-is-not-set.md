# GCP SQL server instance database flag user connections is not set
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000579
FType: GCP SQL server instance database flag user connections is not set
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-sql-server-instance-database-flag-user-connections-is-not-set

## Description

GCP SQL Server instances lacking a defined 'user connections' database flag represent a significant security risk. These instances, by default, allow an unlimited (32,767) number of concurrent connections. GCP SQL Server instances utilize the 'user connections' database flag to limit simultaneous connections. Without this flag set to a controlled value, attackers could potentially launch denial-of-service (DoS) attacks by overwhelming the instance with numerous connection requests. This could disrupt legitimate user access and compromise the availability of the database. A misconfiguration resulting from an unset 'user connections' flag exposes the GCP SQL Server instance to resource exhaustion and service disruption. Setting a reasonable limit on concurrent connections protects against DoS attacks, ensures resource availability for authorized users, and improves overall system stability. To mitigate this risk, explicitly set the 'user connections' database flag on all GCP SQL Server instances to a value appropriate for the expected workload. Regularly review and adjust this setting based on resource utilization and security needs.

## Remediation

Log in to the GCP console Navigate SQL Instances page Click on the reported SQL server instance Click on EDIT If the flag has not been set on the instance, Under 'Customize your instance' section, go to 'Flags and parameters', click on 'ADD FLAG' in the 'New database flag' section, choose the flag 'user connections' from the drop-down menu, and set the value an appropriate value(10-32,767) Click on DONE Click on SAVE If 'Changes requires restart' pop-up appears, click on 'SAVE AND RESTART'
