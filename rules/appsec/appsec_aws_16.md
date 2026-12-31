# AWS RDS DB cluster encryption is disabled misconfiguration detected in code
RuleID: APPSEC_AWS_16
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: bf007096-b372-4921-848c-11b29e042f4f
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-16

## Impact

AWS RDS is a managed DB service enabling quick deployment and management of MySQL, MariaDB, PostgreSQL, Oracle, and Microsoft SQL Server DB engines. Native RDS encryption helps protect your cloud applications and fulfils compliance requirements for data-at-rest encryption.

## How to Fix

To mitigate this issue, set the StorageEncrypted attribute of the AWS::RDS::DBInstance to true. Resources: DB: Type: 'AWS::RDS::DBInstance' Properties: ... + StorageEncrypted: true
