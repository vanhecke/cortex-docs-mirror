# Limitations & supported regions
Applies to: DSPM
Other versions: CLOUD-PM CLOUD-RT `../deployment-steps-and-checklist/fedramp-overview/limitations-and-supported-regions.md`
src: data-security-documentation/onboard-and-configure/fedramp-onboarding/limitations-and-supported-regions

## Service limitations

* **Unsupported features**: FedRAMP Government instances do not currently support these DSPM services:
  * AWS: RDS/Aurora scanning
  * DBaaS: Snowflake, Databricks
  * Microsoft 365
  * Azure: All services (**this is not supported for both DSPM and AISPM services**)
* **Permitted capabilities**: Other capabilities, such as registry scanning, serverless scanning, and agentless disk scanning, are allowed.

## Supported regions

Supported regions are limited to AWS GovCloud regions, Microsoft Azure Government regions, and standard GCP regions.

| Provider | Supported regions |
|---|---|
| AWS GovCloud |

- AWS GovCloud (US-East) - `us-gov-east-1`

- AWS GovCloud (US-West) - `us-gov-west-1`

|
| Azure Government |

- US Gov Arizona - `usgovarizona`

- US Gov Texas - `usgovtexas`

- US Gov Virginia - `usgovvirginia`

|
| GCP | Standard GCP regions (for example, with Assured Workloads) |
