# Route53 A Record does not have Attached Resource misconfiguration detected in code
RuleID: APPSEC2_AWS_23
Sev: MEDIUM
Cat: Public Exposure
Subcat: APIs
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec2-aws-23

## Impact

This check ensures that Route53 A records point to resources part of your Account rather than just random IP addresses. On the platform this check additionally compares IP's against provisioned EIP.

## How to Fix

Resource: aws_route53_record resource "aws_route53_record" "pass" { zone_id = data.aws_route53_zone.primary.zone_id name = "dns.freebeer.site" type = "A" ttl = "300" records = [aws_eip.fixed.public_ip] }
