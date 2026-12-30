# AWS Elasticsearch domain is not configured with HTTPS misconfiguration detected in code

ID: appsec/appsec_aws_83
Severity: Medium
Tags: cortex-cloud, appsec

This rule identifies Elasticsearch domains that are not configured with HTTPS. Amazon Elasticsearch domains allow all traffic to be submitted over HTTPS, ensuring all communications between application and domain are encrypted. It is recommended to enable HTTPS so that all communication between the application and all data access goes across an encrypted communication channel to eliminate man-in-the-middle attacks.

## Response

Resource: AWS::Elasticsearch::Domain Argument: Properties.DomainEndpointOptions.EnforceHTTPS Resources: Resource0: Type: 'AWS::Elasticsearch::Domain' Properties: ... DomainEndpointOptions: + EnforceHTTPS: True
