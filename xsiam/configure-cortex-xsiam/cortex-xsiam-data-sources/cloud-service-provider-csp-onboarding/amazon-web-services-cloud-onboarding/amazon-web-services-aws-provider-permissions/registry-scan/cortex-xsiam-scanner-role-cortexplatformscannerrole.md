---
description: >-
  Review the Amazon Web Services (AWS) permissions that Cortex XSIAM requests
  for the Cortex XSIAM Scanner Role (CortexPlatformScannerRole) in the Registry
  Scan capability.
tags:
  - cortex-xsiam
---

# Cortex XSIAM Scanner Role (CortexPlatformScannerRole)

A second customer-side IAM Role (distinct from `CortexPlatformRole`) created whenever any of Registry Scanning, DSPM, or Serverless Scanning is enabled.

|                               |                                                                                                                                   |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Created when                  | Any of Registry Scanning, Serverless Scanning, or DSPM capabilities are enabled.                                                  |
| Trust                         | `sts:AssumeRole` from Cortex XSIAM scanners principal, gated by `sts:ExternalId` condition                                        |
| Inline statements             | None                                                                                                                              |
| AWS-managed policies          | `ReadOnlyAccess`                                                                                                                  |
| Cortex XSIAM-managed policies | Conditional by capability:Registry Scan: `ECRAccessPolicy`Serverless Scan: `LAMBDAAccessPolicy`DSPM: `Cortex-DSPM-Scanner-Policy` |
| Assignment scope              | Deployment account; at Account Group / Organization scope. Also every member account under the target organizational unit.        |
