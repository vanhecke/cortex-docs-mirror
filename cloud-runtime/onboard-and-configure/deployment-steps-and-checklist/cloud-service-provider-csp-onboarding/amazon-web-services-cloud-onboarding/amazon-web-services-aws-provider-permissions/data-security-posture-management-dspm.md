---
description: >-
  Review the Amazon Web Services (AWS) Data Security Posture Management (DSPM)
  permissions that Cortex Cloud requests during cloud onboarding, organized by
  role and policy.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Data Security Posture Management (DSPM) permissions

Conditional (opt-in). Discovers, classifies, and assesses customer data assets across S3, RDS, DynamoDB, Redshift, and EBS. Unlike CSPM, DSPM reads actual customer data content (object samples and database rows) for sensitive-data classification.

The following table lists the roles and policies that Cortex Cloud uses for Data Security Posture Management (DSPM):

| Role or policy                                                                                                           | Description                                                                                 | Created when            |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- | ----------------------- |
| [DSPM Policy (Cortex-DSPM-Policy)](data-security-posture-management-dspm/dspm-policy-cortex-dspm-policy)                 | A customer-managed policy that DSPM attaches to the Base capability's `CortexPlatformRole`. | DSPM capability enabled |
| [DSPM Policy (Cortex-DSPM-Scanner-Policy)](data-security-posture-management-dspm/dspm-policy-cortex-dspm-scanner-policy) | A customer-managed policy that DSPM attaches to the shared `CortexPlatformScannerRole`.     | DSPM capability enabled |
