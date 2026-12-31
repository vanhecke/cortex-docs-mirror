# AWS RDS database instance is publicly accessible misconfiguration detected in code
RuleID: APPSEC_AWS_17
Sev: MEDIUM
Cat: Public Exposure
Subcat: Database Endpoints
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: b3897fb4-5241-403b-8770-69f90cea0f11
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-17

## Impact

Ensure that all your public AWS Application Load Balancer are integrated with the Web Application Firewall (AWS WAF) service to protect against application-layer attacks. An Application Load Balancer functions at the application layer, the seventh layer of the Open Systems Interconnection (OSI) model. After the load balancer receives a request, it evaluates the listener rules in priority order to determine which rule to apply, and then selects a target from the target group for the rule action. You can configure listener rules to route requests to different target groups based on the content of the application traffic. Routing is performed independently for each target group, even when a target is registered with multiple target groups.

## How to Fix

Resource: AWS::RDS::DBInstance Arguments: Properties.PubliclyAccessible Type: 'AWS::RDS::DBInstance' Properties: ... + PubliclyAccessible: false
