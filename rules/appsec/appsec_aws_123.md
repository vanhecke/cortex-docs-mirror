# VPC endpoint service is not configured for manual acceptance misconfiguration detected in code

ID: appsec/appsec_aws_123
Severity: Low
Tags: cortex-cloud, appsec

Configuring your VPC endpoint service for manual acceptance is recommended because it allows you to review and manually approve or reject incoming connection requests to your VPC. This can be useful for security purposes, as it gives you the ability to review and control which resources are able to connect to your VPC. By default, VPC endpoint services are configured for automatic acceptance, which means that all incoming connection requests are automatically accepted and allowed to connect to your VPC. Configuring your VPC endpoint service for manual acceptance allows you to review and selectively approve or reject incoming connection requests, giving you more control over who can access your VPC.

## Response

Resource: AWS::EC2::VPCEndpointService Arguments: Properties.AcceptanceRequired
