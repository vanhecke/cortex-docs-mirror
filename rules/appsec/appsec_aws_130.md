# AWS VPC subnets should not allow automatic public IP assignment misconfiguration detected in code

ID: appsec/appsec_aws_130
Severity: Low
Tags: cortex-cloud, appsec

VPC subnet is a part of the VPC having its own rules for traffic. Assigning the Public IP to the subnet automatically (on launch) can accidentally expose the instances within this subnet to internet and should be edited to 'No' post creation of the Subnet.

## Response

Resource: aws_subnet Arguments: map_public_ip_on_launch resource "aws_subnet" "test" { ... + map_public_ip_on_launch = false }
