# AWS config is not enabled in all regions misconfiguration detected in code
RuleID: APPSEC_AWS_121
Sev: MEDIUM
Cat: Logging
Subcat: Disabled or missing
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-aws-121

## Impact

AWS Config is a web service that performs the configuration management of supported AWS resources within your account and delivers log files to you. The recorded information includes: the configuration item (AWS resource), relationships between configuration items (AWS resources), and any configuration changes between resources. The AWS configuration item history captured by AWS Config enables security analysis, resource change tracking, and compliance auditing. We recommend you enable AWS Config in all regions.

## How to Fix

Resource: aws_config_configuration_aggregator Arguments: all_regions resource "aws_config_configuration_aggregator" "organization" { name = "example" account_aggregation_source { account_ids = ["123456789012"] + all_regions = true }
