---
description: >-
  Review the Amazon Web Services (AWS) Base permissions that Cortex XSIAM
  requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-xsiam
---

# Base permissions

Base (and Discovery) permissions represent the foundational, mandatory role assignments required to successfully onboard your AWS environment to Cortex XSIAM.

Deployed at every onboarding scope. Provides core asset discovery and CSPM scanning.

The following table lists the roles and policies that Cortex XSIAM uses for Base:

| Role or policy                                                                                                                                              | Description                                                                                                          | Created when                                                       |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [Cortex XSIAM Platform Role (CortexPlatformRole)](base/cortex-xsiam-platform-role-cortexplatformrole)                                                       | The primary customer-side IAM Role that Cortex XSIAM assumes to perform read-only asset discovery and CSPM scanning. | Mandatory for onboarding scopes.                                   |
| [Onboarding Lambda Execution Role (CortexTemplateCustomLambdaExecutionRole)](base/onboarding-lambda-execution-role-cortextemplatecustomlambdaexecutionrole) | Used only during stack creation, a short-lived service role by the onboarding registration Lambda.                   | Mandatory. All onboarding scopes. Lambda runs once on stack CREATE |
