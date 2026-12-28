---
description: >-
  Review supported regions and known limitations for Cortex Cloud deployment and
  onboarding.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Limitations & supported regions

### **Service limitations**

* **Unsupported features**: FedRAMP Government instances do not currently support these DSPM services:
  * AWS: RDS/Aurora scanning
  * DBaaS: Snowflake, Databricks
  * Microsoft 365
  * Azure: All services (**this is not supported for both DSPM and AISPM services**)
* **Permitted capabilities**: Other capabilities, such as registry scanning, serverless scanning, and agentless disk scanning, are allowed.

### **Supported regions**

Supported regions are limited to AWS GovCloud regions, Microsoft Azure Government regions, and standard GCP regions.

<table data-header-hidden><thead><tr><th width="181.515625"></th><th></th></tr></thead><tbody><tr><td>Provider</td><td>Supported regions</td></tr><tr><td>AWS GovCloud</td><td><ul><li>AWS GovCloud (US-East) - <code>us-gov-east-1</code></li><li>AWS GovCloud (US-West) - <code>us-gov-west-1</code></li></ul></td></tr><tr><td>Azure Government</td><td><ul><li>US Gov Arizona - <code>usgovarizona</code></li><li>US Gov Texas - <code>usgovtexas</code></li><li>US Gov Virginia - <code>usgovvirginia</code></li></ul></td></tr><tr><td>GCP</td><td>Standard GCP regions (for example, with Assured Workloads)</td></tr></tbody></table>

<br>
