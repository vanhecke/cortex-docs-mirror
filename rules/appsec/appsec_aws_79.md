# AWS EC2 instance not configured with Instance Metadata Service v2 (IMDSv2) misconfiguration detected

ID: appsec/appsec_aws_79
Severity: High
Tags: cortex-cloud, appsec

The Instance Metadata Service (IMDS) is an on-instance component used by code on the instance to securely access instance metadata. You can access instance metadata from a running instance using one of the following methods: Instance Metadata Service Version 1 (IMDSv1) -- a request/response method Instance Metadata Service Version 2 (IMDSv2) -- a session-oriented method As a request/response method IMDSv1 is prone to local misconfigurations: Open proxies, open NATs and routers, server-side reflection vulnerabilities. One way or another, local software might access local-only data.

## Response

Resource: AWS::EC2::LaunchTemplate Arguments: Properties.MetadataOptions.HttpEndpoint / Properties.MetadataOptions.HttpTokens Resources: IMDSv1Disabled: Type: AWS::EC2::LaunchTemplate Properties: ... LaunchTemplateData: ... + MetadataOptions: + HttpEndpoint: disabled IMDSv2Enabled: Type: AWS::EC2::LaunchTemplate Properties: ... LaunchTemplateData: ... + MetadataOptions: + HttpTokens: required
