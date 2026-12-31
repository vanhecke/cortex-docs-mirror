# GCP SQL database instance does not have backup configuration enabled misconfiguration detected in co
RuleID: APPSEC_GCP_14
Sev: HIGH
Cat: Storage
Subcat: Backups
FW: Terraform, Terraform Plan
Prov: GCP
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-gcp-14

## Impact

Cloud SQL is a fully managed relational database service for MySQL, PostgreSQL and SQL Server. It offers data encryption at rest and in transit, Private connectivity with VPC and user-controlled network access with firewall protection. Backups provide a way to restore a Cloud SQL instance to recover lost data or recover from a problem with your instance. We recommend you enable automated backups for instances that contain data of high importance.
