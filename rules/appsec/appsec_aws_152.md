# AWS Elastic Load Balancer v2 (ELBv2) with cross-zone load balancing disabled misconfiguration detect
RuleID: APPSEC_AWS_152
Sev: LOW
Cat: Public Exposure
Subcat: Load Balancing
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: 451f1e52-5b46-4ef7-8341-6055e3066398
Tags: cortex-cloud; appsec
src: iac-security/networking/appsec-aws-152

## Impact

Cross-zone load balancing is a feature that distributes incoming traffic evenly across the healthy targets in all enabled availability zones. This can help to ensure that your application is able to handle more traffic and reduce the risk of any single availability zone becoming overloaded and might be impact Load balancer's performance

## How to Fix

Resource: aws_lb Arguments: enable_cross_zone_load_balancing resource "aws_secretsmanager_secret" "example" { name = "example" + kms_key_id = "arn:kuku:kisi" }
