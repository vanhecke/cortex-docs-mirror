---
description: >-
  Review the Amazon Web Services (AWS) Registry Scan permissions that Cortex
  Data Security requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-data-security
---

# Registry Scan permissions

Conditional (opt-in). Lets Cortex Data Security pull customer container images from Amazon ECR for security scanning.

The following table lists the roles and policies that Cortex Data Security uses for Registry Scan:

| Role or policy                                                                                                                             | Description                                                                                                                                              | Created when                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| [Cortex Data Security Scanner Role (CortexPlatformScannerRole)](registry-scan/cortex-data-security-scanner-role-cortexplatformscannerrole) | A second customer-side IAM Role (distinct from `CortexPlatformRole`) created whenever any of Registry Scanning, DSPM, or Serverless Scanning is enabled. | Any of Registry Scanning, Serverless Scanning, or DSPM capabilities are enabled. |
| [Registry Scanning Policy (ECRAccessPolicy)](registry-scan/registry-scanning-policy-ecraccesspolicy)                                       | A customer-managed policy that adds ECR pull access to the shared scanner role.                                                                          | Registry scanning capability enabled.                                            |
