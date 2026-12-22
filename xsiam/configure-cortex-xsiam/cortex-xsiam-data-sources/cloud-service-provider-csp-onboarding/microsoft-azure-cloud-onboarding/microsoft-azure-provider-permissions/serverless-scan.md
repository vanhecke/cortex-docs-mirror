---
description: >-
  Review the Microsoft Azure Serverless Scan permissions that Cortex XSIAM
  requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-xsiam
---

# Serverless Scan permissions

Conditional (opt-in). Deployed only when serverless scanning is enabled. Retrieves Function App / Web App publish profiles to download function code for scanning.

The following table lists the roles and policies that Cortex XSIAM uses for Serverless Scan:

| Role or policy                                                                                                                       | Description                                                                                                                                 | Created when                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| [Serverless Scanning Role (serverlessScanningRole-{suffix})](serverless-scan/serverless-scanning-role-serverlessscanningrole-suffix) | Custom Azure RBAC role granting read access to App Service and Function App configuration, and the ability to retrieve the publish profile. | Serverless Scanning capability enabled.                                                              |
| [Private serverless role (PrivateServerlessRole-{suffix})](serverless-scan/private-serverless-role-privateserverlessrole-suffix)     | Custom Azure RBAC role that lets Cortex XSIAM approve the private endpoint connection used to scan private serverless functions.            | You opt in to private serverless function scanning. Requires serverless scanning to also be enabled. |
