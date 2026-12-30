# AWS EBS volume region with encryption is disabled misconfiguration detected in code

ID: appsec/appsec_aws_106
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies AWS regions in which new EBS volumes are getting created without any encryption. Encrypting data at rest reduces unintentional exposure of data stored in EBS volumes. It is recommended to configure EBS volume at the regional level so that every new EBS volume created in that region will be enabled with encryption by using a provided encryption key.

## Response

Resource: aws_ebs_encryption_by_default Arguments: enabled resource "aws_ebs_encryption_by_default" "enabled" { + enabled = true }
