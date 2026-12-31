# AWS Redshift does not have require_ssl configured misconfiguration detected in code
RuleID: APPSEC_AWS_105
Sev: LOW
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: 7446ad28-8502-4d71-b334-18cef8d85a2b
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-105

## Impact

This rule identifies Redshift databases in which data connection to and from is occurring on an insecure channel. SSL connections ensures the security of the data in transit.

## How to Fix

Resource: AWS::Redshift::ClusterParameterGroup Arguments: Properties.Parameters Type: AWS::Redshift::ClusterParameterGroup Properties: ... Parameters: + - ParameterName: "require_ssl" + ParameterValue: "true"
