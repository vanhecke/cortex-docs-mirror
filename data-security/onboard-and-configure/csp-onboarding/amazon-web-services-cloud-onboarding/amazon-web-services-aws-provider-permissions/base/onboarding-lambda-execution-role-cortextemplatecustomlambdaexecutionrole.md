---
description: >-
  Review the Amazon Web Services (AWS) permissions that Cortex Data Security
  requests for the Onboarding Lambda Execution Role
  (CortexTemplateCustomLambdaExecutionRole) in the Base capability.
tags:
  - cortex-data-security
---

# Onboarding Lambda Execution Role (CortexTemplateCustomLambdaExecutionRole)

Used only during stack creation, a short-lived service role by the onboarding registration Lambda.

|                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Created when         | Mandatory. All onboarding scopes. Lambda runs once on stack CREATE                                                                                                                                                                                                                                                                                                                                                                                   |
| Trust                | Service: `lambda.amazonaws.com` (`sts:AssumeRole`)                                                                                                                                                                                                                                                                                                                                                                                                   |
| Inline statements    | None                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| AWS-managed policies | AWS-managed `service-role/AWSLambdaBasicExecutionRole` (CloudWatch Logs write).At Organization scope only, also `AWS-managed AWSOrganizationsReadOnlyAccess`. The Lambda calls `organizations:DescribeOrganization` once on stack CREATE to read the customer's AWS Organizations metadata (management-account ID, root ID, feature set) so the StackSet can be configured to fan out the Cortex Data Security roles to the correct member accounts. |
| Lifecycle            | Short-lived; used only during stack creation                                                                                                                                                                                                                                                                                                                                                                                                         |
| Assignment scope     | Deployment account only                                                                                                                                                                                                                                                                                                                                                                                                                              |
