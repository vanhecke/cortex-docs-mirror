# AWS Elastic Load Balancer v2 (ELBv2) with cross-zone load balancing disabled misconfiguration detect

ID: appsec/appsec_aws_152
Severity: Low
Tags: cortex-cloud, appsec

Cross-zone load balancing is a feature that distributes incoming traffic evenly across the healthy targets in all enabled availability zones. This can help to ensure that your application is able to handle more traffic and reduce the risk of any single availability zone becoming overloaded and might be impact Load balancer's performance

## Response

Resource: aws_lb Arguments: enable_cross_zone_load_balancing resource "aws_secretsmanager_secret" "example" { name = "example" + kms_key_id = "arn:kuku:kisi" }
