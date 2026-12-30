# AWS Elastic Load Balancer v2 (ELBv2) listener that allow connection requests over HTTP misconfigurat

ID: appsec/appsec_aws_2
Severity: Medium
Tags: cortex-cloud, appsec

This rule identifies Elastic Load Balancers v2 (ELBv2) listener that are configured to accept connection requests over HTTP instead of HTTPS. As a best practice, use the HTTPS protocol to encrypt the communication between the application clients and the application load balancer.

## Response

Resource: AWS::ElasticLoadBalancingV2::Listener Arguments: Properties.Protocol / Properties.DefaultActions Resources: ListenerHTTPS: Type: AWS::ElasticLoadBalancingV2::Listener Properties: ... # Option 1: + Protocol: HTTPS # Or TCP / TLS / UDP / TCP_UDP # Option 2: + DefaultActions: + - Type: redirect + RedirectConfig: + Protocol: HTTPS ...
