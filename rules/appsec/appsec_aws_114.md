# AWS EMR cluster is not configured with Kerberos Authentication misconfiguration detected in code
RuleID: APPSEC_AWS_114
Sev: LOW
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: 0ac889c6-a0e6-45f1-bb4e-ae3544b59d8c
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-aws-114

## Impact

Ensuring that the Kerberos Realm is set can help to improve the security of your EMR clusters by allowing you to more effectively manage and control access to your clusters. For example, you can use the Kerberos Realm to specify which users and groups are allowed to access your clusters, and which actions they are allowed to perform.

## How to Fix

Resource: aws_emr_cluster Arguments: kerberos_attributes.realm resource "aws_emr_cluster" "test" { ... kerberos_attributes { kdc_admin_password = "somePassword" + realm = "EC2.INTERNAL" } }resource "aws_emr_cluster" "test" { ... kerberos_attributes { kdc_admin_password = "somePassword" + realm = "EC2.INTERNAL" } }
