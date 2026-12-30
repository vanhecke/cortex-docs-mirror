# AWS RDS DB cluster encryption is disabled misconfiguration detected in code

ID: appsec/appsec_aws_16
Severity: Low
Tags: cortex-cloud, appsec

AWS RDS is a managed DB service enabling quick deployment and management of MySQL, MariaDB, PostgreSQL, Oracle, and Microsoft SQL Server DB engines. Native RDS encryption helps protect your cloud applications and fulfils compliance requirements for data-at-rest encryption.

## Response

To mitigate this issue, set the StorageEncrypted attribute of the AWS::RDS::DBInstance to true. Resources: DB: Type: 'AWS::RDS::DBInstance' Properties: ... + StorageEncrypted: true
