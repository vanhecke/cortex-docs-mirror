# AWS VPC Flow Logs not enabled misconfiguration detected in code
RuleID: APPSEC2_AWS_11
Sev: LOW
Cat: Logging
Subcat: Disabled or missing
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: 58dbed8c-b9d5-4059-8891-ab0de8283cdd
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec2-aws-11

## Impact

VPC Flow Logs is a feature that enables you to capture information about the IP traffic going to and from network interfaces in your VPC. After you have created a flow log, you can view and retrieve its data in Amazon CloudWatch Logs. VPC Flow Logs provide visibility into network traffic that traverses the VPC. We recommend that VPC Flow Logs are enabled for packet Rejects for VPCs to help detect anomalous traffic and insight during security workflows.

## How to Fix

Resource: aws_flow_log + aws_vpc Arguments: vpc_id (of aws_flow_log) resource "aws_flow_log" "example" { iam_role_arn = "arn" log_destination = "log" traffic_type = "ALL" + vpc_id = aws_vpc.ok_vpc.id } resource "aws_vpc" "ok_vpc" { cidr_block = "10.0.0.0/16" }
