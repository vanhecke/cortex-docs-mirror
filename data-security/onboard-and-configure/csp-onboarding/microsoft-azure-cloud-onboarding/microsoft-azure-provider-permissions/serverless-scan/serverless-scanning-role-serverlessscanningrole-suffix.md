---
description: >-
  Review the Microsoft Azure permissions that Cortex Data Security requests for
  the Serverless Scanning Role (serverlessScanningRole-{suffix}) in the
  Serverless Scan capability.
tags:
  - cortex-data-security
---

# Serverless Scanning Role (serverlessScanningRole-{suffix})

Custom Azure RBAC role granting read access to App Service and Function App configuration, and the ability to retrieve the publish profile.

|                  |                                                                                                                      |
| ---------------- | -------------------------------------------------------------------------------------------------------------------- |
| Created when     | Serverless Scanning capability enabled.                                                                              |
| Assigned to      | Cortex Data Security Service Principal.                                                                              |
| Assignment scope | Matches the onboarded scope.                                                                                         |
| Used by          | Cortex Data Security serverless scanner, on each scan cycle, to retrieve Function App and Web App code for analysis. |

**`serverlessScanningRole-{suffix}` permissions:**

| Permission                             | Description                                                                                                                                                                                                                                                                                                                                |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Microsoft.Web/sites/config/list/action | List the non-public App Service / Function App configuration values, including app settings and connection strings. Cortex Data Security uses this to identify the function's runtime, handler, and referenced packages so it can correctly pull and scan the deployment artifact.                                                         |
| Microsoft.Web/sites/publishxml/action  | Retrieve the App Service / Function App publishing profile (the .publishsettings XML containing deployment credentials and Kudu/SCM endpoints). Cortex Data Security uses these credentials only to download the function's deployed code package for serverless vulnerability scanning, and never modifies the site or its configuration. |
| Microsoft.Web/sites/read               | Read App Service and Function App resource metadata such as name, resource group, runtime stack, and SKU. Cortex Data Security uses this to discover the inventory of serverless workloads that should be scanned and to correlate scan findings back to each function.                                                                    |
