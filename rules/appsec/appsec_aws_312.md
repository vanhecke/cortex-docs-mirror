# Elastic Beanstalk environments do not have enhanced health reporting enabled misconfiguration detect
RuleID: APPSEC_AWS_312
Sev: HIGH
Cat: Monitoring
Subcat: Resource Health
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/monitoring/appsec-aws-312

## Impact

This rule is checking to make sure that Elastic Beanstalk environments have enhanced health reporting enabled. Enhanced health reporting is a feature that provides additional information about resource utilization and instance health, making it easier to identify and troubleshoot issues. Not having this feature enabled could potentially lead to undetected operational issues, resulting in downtime or impaired system performance. Monitoring and troubleshooting are key elements in maintaining system stability and performance, thus the absence of enhanced health reporting is a high risk.

## How to Fix

Resource: aws_elastic_beanstalk_environment Arguments: namespace, HealthStreamingEnabled In order to fix this issue, you need to enable enhanced health reporting in your Elastic Beanstalk environment configuration. resource "aws_elastic_beanstalk_environment" "pass" { name = "beany" application = var.elastic_beanstalk_application_name description = var.description tier = var.tier solution_stack_name = var.solution_stack_name wait_for_ready_timeout = var.wait_for_ready_timeout version_label = var.version_label tags = local.tags + setting { + namespace = "aws:elasticbeanstalk:healthreporting:system" + name = "HealthStreamingEnabled" + value = "true" + } }
