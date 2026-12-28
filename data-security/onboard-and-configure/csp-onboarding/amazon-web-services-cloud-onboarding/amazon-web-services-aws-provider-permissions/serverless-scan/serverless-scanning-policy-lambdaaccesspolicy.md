---
description: >-
  Review the Amazon Web Services (AWS) permissions that Cortex Data Security
  requests for the Serverless Scanning Policy (LAMBDAAccessPolicy) in the
  Serverless Scan capability.
tags:
  - cortex-data-security
---

# Serverless Scanning Policy (LAMBDAAccessPolicy)

A customer-managed policy that Serverless Scanning attaches to the shared `CortexPlatformScannerRole`.

|                    |                                                                                                            |
| ------------------ | ---------------------------------------------------------------------------------------------------------- |
| Created when       | Serverless Scanning capability enabled.                                                                    |
| Attached to        | `CortexPlatformScannerRole`                                                                                |
| Read/write profile | Read-only access to Lambda function code, configuration, and layer versions. No invoke, update, or delete. |

**`LAMBDAAccessPolicy` permissions:**

| Permission                      | Purpose                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| lambda:GetFunction              | Retrieve a Lambda function's configuration along with a presigned URL to download its deployment package (code zip or container image manifest). Cortex Data Security uses this presigned URL to pull the function's code into the scanner so it can be statically analyzed for vulnerabilities, malware, and embedded secrets.                                                                                         |
| lambda:GetFunctionConfiguration | Retrieve a Lambda function's configuration metadata (runtime, handler, environment variables, layers, execution role, VPC settings, and timeout) without returning the code download URL. Cortex Data Security uses these settings to determine how to interpret the function (runtime/handler), which layers must also be fetched, and to flag risky configuration such as plaintext secrets in environment variables. |
| lambda:GetLayerVersion          | Retrieve a specific version of a Lambda layer, including a presigned URL to download the layer's content. Cortex Data Security uses this to download every layer referenced by a scanned function so the layer code is included in the same vulnerability, malware, and secrets analysis applied to the function itself.                                                                                                |
