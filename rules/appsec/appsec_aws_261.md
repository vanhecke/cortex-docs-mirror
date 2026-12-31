# AWS HTTP and HTTPS target groups do not define health check misconfiguration detected in code
RuleID: APPSEC_AWS_261
Sev: LOW
Cat: Compute
Subcat: Unsanctioned Resource Or Type
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-aws-261

## Impact

Health checks ensure that a target is reachable before sending traffic from a load balancer to the endpoint. This is a best practice compared to blindly sending traffic to what can be unhealthy targets.

## How to Fix

Resource: aws_lb_target_group, aws_alb_target_group Arguments: health_check resource "aws_alb_target_group" "example" { name = "target-group-1" port = 80 protocol = "HTTP" * has to be HTTP 200 or fails* }
