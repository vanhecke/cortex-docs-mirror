# FedRAMP limitations and supported government cloud regions
> Review Cortex XSIAM FedRAMP feature limitations and supported government cloud regions for federal deployments.
Applies to: XSIAM
Topics: compliance
src: cortex-xsiam/onboard-cortex-xsiam/deployment-steps/fedramp-overview/limitations-and-supported-regions

Cortex XSIAM FedRAMP Government deployments support specific cloud services and regions. Review these service limitations before onboarding federal cloud environments.

### FedRAMP service limitations

* **Unsupported features**: FedRAMP Government instances do not currently support these DSPM services:
  * AWS: RDS/Aurora scanning
  * DBaaS: Snowflake, Databricks
  * Microsoft 365
  * Azure: All services (**this is not supported for both DSPM and AISPM services**)
* **Permitted capabilities**: Other capabilities, such as registry scanning, serverless scanning, and agentless disk scanning, are allowed.

### Supported government cloud regions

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
