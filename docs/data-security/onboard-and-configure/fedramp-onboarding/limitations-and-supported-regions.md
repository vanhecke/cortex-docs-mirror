# Limitations & supported regions

Path: Cortex Data Security Documentation > Onboard and configure > FedRAMP onboarding > Limitations & supported regions
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/fedramp-onboarding/limitations-and-supported-regions
Products: cortex-data-security
## Service limitations

* **Unsupported features**: FedRAMP Government instances do not currently support these DSPM services:
  * AWS: RDS/Aurora scanning
  * DBaaS: Snowflake, Databricks
  * Microsoft 365
  * Azure: All services (**this is not supported for both DSPM and AISPM services**)
* **Permitted capabilities**: Other capabilities, such as registry scanning, serverless scanning, and agentless disk scanning, are allowed.

## Supported regions

Supported regions are limited to AWS GovCloud regions, Microsoft Azure Government regions, and standard GCP regions.

- AWS GovCloud: AWS GovCloud (US-East) - `us-gov-east-1`
- AWS GovCloud: AWS GovCloud (US-West) - `us-gov-west-1`
- Azure Government: US Gov Arizona - `usgovarizona`
- Azure Government: US Gov Texas - `usgovtexas`
- Azure Government: US Gov Virginia - `usgovvirginia`
- GCP: Standard GCP regions (for example, with Assured Workloads)
