---
description: >-
  Review the Microsoft Azure permissions that Cortex Cloud requests for the
  Serverless Scanning Role (serverlessScanningRole-{suffix}) in the Serverless
  Scan capability.
tags:
  - cortex-cloud
  - cortex-cloud-posture
---

# Serverless Scanning Role (serverlessScanningRole-{suffix})

Custom Azure RBAC role granting read access to App Service and Function App configuration, and the ability to retrieve the publish profile.

|                  |                                                                                                              |
| ---------------- | ------------------------------------------------------------------------------------------------------------ |
| Created when     | Serverless Scanning capability enabled.                                                                      |
| Assigned to      | Cortex Cloud Service Principal.                                                                              |
| Assignment scope | Matches the onboarded scope.                                                                                 |
| Used by          | Cortex Cloud serverless scanner, on each scan cycle, to retrieve Function App and Web App code for analysis. |

**`serverlessScanningRole-{suffix}` permissions:**

| Permission                             | Description                                                                                                                                                                                                                                                                                                                        |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Microsoft.Web/sites/config/list/action | List the non-public App Service / Function App configuration values, including app settings and connection strings. Cortex Cloud uses this to identify the function's runtime, handler, and referenced packages so it can correctly pull and scan the deployment artifact.                                                         |
| Microsoft.Web/sites/publishxml/action  | Retrieve the App Service / Function App publishing profile (the .publishsettings XML containing deployment credentials and Kudu/SCM endpoints). Cortex Cloud uses these credentials only to download the function's deployed code package for serverless vulnerability scanning, and never modifies the site or its configuration. |
| Microsoft.Web/sites/read               | Read App Service and Function App resource metadata such as name, resource group, runtime stack, and SKU. Cortex Cloud uses this to discover the inventory of serverless workloads that should be scanned and to correlate scan findings back to each function.                                                                    |
