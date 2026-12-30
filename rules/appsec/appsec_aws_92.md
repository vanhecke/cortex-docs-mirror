# AWS Elastic Load Balancer (Classic) with access log disabled misconfiguration detected in code

ID: appsec/appsec_aws_92
Severity: Low
Tags: cortex-cloud, appsec

These access logs can be used to analyze traffic patterns and troubleshoot security and operational issues. Access logging is an optional feature of ELB that is disabled by default.

## Response

Resource: AWS::ElasticLoadBalancing::LoadBalancer Arguments: Properties.AccessLoggingPolicy.Enabled Resources: Resource0: Type: 'AWS::ElasticLoadBalancing::LoadBalancer' Properties: ... AccessLoggingPolicy: ... + Enabled: true
