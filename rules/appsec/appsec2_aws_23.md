# Route53 A Record does not have Attached Resource misconfiguration detected in code

ID: appsec/appsec2_aws_23
Severity: Medium
Tags: cortex-cloud, appsec

This check ensures that Route53 A records point to resources part of your Account rather than just random IP addresses. On the platform this check additionally compares IP's against provisioned EIP.

## Response

Resource: aws_route53_record resource "aws_route53_record" "pass" { zone_id = data.aws_route53_zone.primary.zone_id name = "dns.freebeer.site" type = "A" ttl = "300" records = [aws_eip.fixed.public_ip] }
