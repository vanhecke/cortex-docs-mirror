# AWS RDS instance is not encrypted
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_INSTANCE
Clouds: AWS
FID: 60000021
FType: AWS RDS instance is not encrypted
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-instance-is-not-encrypted

## Description

Unencrypted Amazon RDS instances pose a significant security risk, allowing unauthorized access to sensitive data stored within the database. This misconfiguration exposes the database to potential data breaches and compromises if the instance is compromised. Amazon RDS offers server-side encryption at rest using AWS Key Management Service ('AWS KMS'). Disabling this crucial security setting leaves the database vulnerable to attacks targeting the underlying infrastructure. Successful exploitation could lead to data exfiltration, unauthorized modification, or complete database takeover. Untrusted IP addresses accessing an unencrypted instance pose a particularly high risk. The impact of this misconfiguration includes potential regulatory non-compliance, reputational damage, and significant financial losses due to data breaches and recovery efforts. Encrypting data at rest is a fundamental security best practice, protecting data even if the underlying instance is compromised. Data encryption minimizes the impact of a potential security breach. To mitigate this risk, ensure all Amazon RDS instances are encrypted. Regularly audit your RDS instances to verify encryption status. Implement strong access controls, including limiting access to only trusted IP addresses, and regularly rotate your keys.

## Remediation

Amazon RDS instance can only be encrypted at the time of DB instance creation. So to resolve this alert, create a new DB instance with encryption and then migrate all required DB instance data from the reported DB instance to this newly created DB instance. To create RDS DB instance with encryption, follow the instructions mentioned in below reference link based on your Database vendor: http://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.Encryption.html
