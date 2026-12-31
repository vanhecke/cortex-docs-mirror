# AWS Elastic Load Balancer v2 (ELBv2) listener that allow connection requests over HTTP misconfigurat
RuleID: APPSEC_AWS_2
Sev: MEDIUM
Cat: Public Exposure
Subcat: Load Balancing
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: b50c6eb5-eb27-4a28-978d-11984bf326c5
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-2

## Impact

This rule identifies Elastic Load Balancers v2 (ELBv2) listener that are configured to accept connection requests over HTTP instead of HTTPS. As a best practice, use the HTTPS protocol to encrypt the communication between the application clients and the application load balancer.

## How to Fix

Resource: AWS::ElasticLoadBalancingV2::Listener Arguments: Properties.Protocol / Properties.DefaultActions Resources: ListenerHTTPS: Type: AWS::ElasticLoadBalancingV2::Listener Properties: ... # Option 1: + Protocol: HTTPS # Or TCP / TLS / UDP / TCP_UDP # Option 2: + DefaultActions: + - Type: redirect + RedirectConfig: + Protocol: HTTPS ...
