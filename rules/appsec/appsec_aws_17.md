# AWS RDS database instance is publicly accessible misconfiguration detected in code

ID: appsec/appsec_aws_17
Severity: Medium
Tags: cortex-cloud, appsec

Ensure that all your public AWS Application Load Balancer are integrated with the Web Application Firewall (AWS WAF) service to protect against application-layer attacks. An Application Load Balancer functions at the application layer, the seventh layer of the Open Systems Interconnection (OSI) model. After the load balancer receives a request, it evaluates the listener rules in priority order to determine which rule to apply, and then selects a target from the target group for the rule action. You can configure listener rules to route requests to different target groups based on the content of the application traffic. Routing is performed independently for each target group, even when a target is registered with multiple target groups.

## Response

Resource: AWS::RDS::DBInstance Arguments: Properties.PubliclyAccessible Type: 'AWS::RDS::DBInstance' Properties: ... + PubliclyAccessible: false
