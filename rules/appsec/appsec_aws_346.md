# Network Firewall Policy does not define an encryption configuration that uses a CMK misconfiguration
RuleID: APPSEC_AWS_346
Sev: HIGH
Cat: Storage
Subcat: Encryption
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-346

## Impact

This rule is aimed at ensuring that a Network Firewall Policy includes an encryption configuration that employs a Customer Master Key (CMK). The absence or improper configuration of a CMK in a network firewall policy could lead to sub-optimal encryption of data, making it more vulnerable to unauthorized access, breaches, or leakage. This could compromise the security and integrity of the data, violating best practices for data protection and potentially non-compliance with regulations. Therefore, to maintain high security and data protection standards, it's essential to have an encryption configuration that utilizes a Customer Master Key.

## How to Fix

Resource: aws_networkfirewall_firewall_policy Arguments: encryption_configuration.key_id To fix this issue, you need to specify an encryption configuration that uses a Customer Managed Key (CMK) while defining your AWS Network Firewall Policy. Here's how you can do it: resource "aws_networkfirewall_firewall_policy" "example" { name = "example_policy" ... encryption_configuration { key_id = aws_kms_key.example.arn } }
