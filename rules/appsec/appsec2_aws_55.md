# AWS EMR cluster is not configured with security configuration misconfiguration detected in code

ID: appsec/appsec2_aws_55
Severity: Low
Tags: cortex-cloud, appsec

This rule detects if an AWS EMR cluster is not configured with a security configuration. The security configuration of an EMR cluster determines things like encryption settings and security group rules. If such a configuration is not set, the cluster may be vulnerable to attacks or data breaches.

## Response

Resource: aws_emr_cluster Arguments: security_configuration To fix the issue, name a valid security configuration in the security_configuration argument of the aws_emr_cluster resource. Secure code example: The above code is secure because it names a valid security configuration for the AWS EMR cluster, reducing its vulnerability to attacks or data breaches. resource "aws_emr_cluster" "example" { ... security_configuration = aws_emr_security_configuration.example.name ... }
