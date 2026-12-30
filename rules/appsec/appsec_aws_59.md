# AWS API gateway methods are publicly accessible misconfiguration detected in code

ID: appsec/appsec_aws_59
Severity: Low
Tags: cortex-cloud, appsec

AWS API gateway methods are by default publicly accessible. All of the methods configured as part of the API should be protected by an Authorizer or an API key. Unprotected API's can lead to data leaks and security breaches. We recommend you configure a custom authorizer OR an API key for every method in the API Gateway.

## Response

Resource: AWS::ApiGateway::Method Arguments: Properties.HttpMethod / Properties.AuthorizationType / Properties.ApiKeyRequired Resources: ProtectedExample1: Type: 'AWS::ApiGateway::Method' Properties: ... + HttpMethod: OPTIONS AuthorizationType: NONE ... ProtectedExample2: Type: 'AWS::ApiGateway::Method' Properties: ... HttpMethod: GET AuthorizationType: NONE + ApiKeyRequired: true ... ProtectedExample3: Type: 'AWS::ApiGateway::Method' Properties: ... HttpMethod: GET + AuthorizationType: AWS_IAM # or other valid authorization types ...
