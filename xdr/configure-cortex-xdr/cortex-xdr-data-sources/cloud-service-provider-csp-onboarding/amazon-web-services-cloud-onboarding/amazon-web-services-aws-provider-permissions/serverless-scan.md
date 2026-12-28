---
description: >-
  Review the Amazon Web Services (AWS) Serverless Scan permissions that Cortex
  XDR requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-xdr
---

# Serverless Scan permissions

Conditional (opt-in). Lets Cortex XDR read AWS Lambda function code, configuration, and layer versions for security scanning. Read-only: no invoke, update, or delete.

The following table lists the roles and policies that Cortex XDR uses for Serverless Scan:

| Role or policy                                                                                                   | Description                                                                                            | Created when                            |
| ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | --------------------------------------- |
| [Serverless Scanning Policy (LAMBDAAccessPolicy)](serverless-scan/serverless-scanning-policy-lambdaaccesspolicy) | A customer-managed policy that Serverless Scanning attaches to the shared `CortexPlatformScannerRole`. | Serverless Scanning capability enabled. |
