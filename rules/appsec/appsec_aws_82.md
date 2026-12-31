# Athena workgroup does not prevent disabling encryption misconfiguration detected in code
RuleID: APPSEC_AWS_82
Sev: MEDIUM
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-82

## Impact

You can configure settings at the workgroup level, enforce control over the workgroup. This only affects you if you run queries in the workgroup; if you do, workgroup settings are used. If a query runs in a workgroups and the workgroup overrides client-side settings, Athena uses the workgroup's settings for encryption. It also overrides any other settings specified for the query in the console, by using API operations, or with drivers.

## How to Fix

Resource: AWS::Athena::WorkGroup Arguments: Properties.WorkGroupConfiguration.EnforceWorkGroupConfiguration Resources: MyAthenaWorkGroup: Type: AWS::Athena::WorkGroup Properties: ... + WorkGroupConfiguration: + EnforceWorkGroupConfiguration: true ...
