# ALB does not drop HTTP headers misconfiguration detected in code

ID: appsec/appsec_aws_131
Severity: Medium
Tags: cortex-cloud, appsec

This rule ensures that Application Load Balancers (ALBs) are configured to drop HTTP headers that do not conform to RFC specifications. This improves security by preventing header injection attacks and other potential misuse of faulty headers.

## Response

To mitigate this issue, ensure the LoadBalancerAttributes parameter in the AWS::ElasticLoadBalancingV2::LoadBalancer resource includes the attribute routing.http.drop_invalid_header_fields.enabled set to true. Example: { "Resources": { "MyLoadBalancer": { "Type": "AWS::ElasticLoadBalancingV2::LoadBalancer", "Properties": { ... "Type": "application", "LoadBalancerAttributes": [ { "Key": "routing.http.drop_invalid_header_fields.enabled", "Value": "true" } ] } } } } --- Resources: MyLoadBalancer: Type: AWS::ElasticLoadBalancingV2::LoadBalancer Properties: ... Type: application LoadBalancerAttributes: - Key: routing.http.drop_invalid_header_fields.enabled Value: "true"
