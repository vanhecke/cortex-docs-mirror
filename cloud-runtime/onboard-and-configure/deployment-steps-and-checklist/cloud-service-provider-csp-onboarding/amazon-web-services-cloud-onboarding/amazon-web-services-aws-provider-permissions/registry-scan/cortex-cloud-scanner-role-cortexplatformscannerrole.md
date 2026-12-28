---
description: >-
  Review the Amazon Web Services (AWS) permissions that Cortex Cloud requests
  for the Cortex Cloud Scanner Role (CortexPlatformScannerRole) in the Registry
  Scan capability.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Cortex Cloud Scanner Role (CortexPlatformScannerRole)

A second customer-side IAM Role (distinct from `CortexPlatformRole`) created whenever any of Registry Scanning, DSPM, or Serverless Scanning is enabled.

|                               |                                                                                                                                   |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Created when                  | Any of Registry Scanning, Serverless Scanning, or DSPM capabilities are enabled.                                                  |
| Trust                         | `sts:AssumeRole` from Cortex Cloud scanners principal, gated by `sts:ExternalId` condition                                        |
| Inline statements             | None                                                                                                                              |
| AWS-managed policies          | `ReadOnlyAccess`                                                                                                                  |
| Cortex Cloud-managed policies | Conditional by capability:Registry Scan: `ECRAccessPolicy`Serverless Scan: `LAMBDAAccessPolicy`DSPM: `Cortex-DSPM-Scanner-Policy` |
| Assignment scope              | Deployment account; at Account Group / Organization scope. Also every member account under the target organizational unit.        |
