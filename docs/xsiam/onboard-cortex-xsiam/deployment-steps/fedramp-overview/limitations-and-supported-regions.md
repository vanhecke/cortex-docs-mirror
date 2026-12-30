# FedRAMP limitations and supported government cloud regions

Path: Cortex XSIAM Documentation > Onboard Cortex XSIAM > Deployment steps > FedRAMP overview > FedRAMP limitations and supported government cloud regions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/onboard-cortex-xsiam/deployment-steps/fedramp-overview/limitations-and-supported-regions
Products: cortex-xsiam, compliance
Summary: Review Cortex XSIAM FedRAMP feature limitations and supported government cloud regions for federal deployments.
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

- AWS GovCloud: AWS GovCloud (US-East) - `us-gov-east-1`
- AWS GovCloud: AWS GovCloud (US-West) - `us-gov-west-1`
- Azure Government: US Gov Arizona - `usgovarizona`
- Azure Government: US Gov Texas - `usgovtexas`
- Azure Government: US Gov Virginia - `usgovvirginia`
- GCP: Standard GCP regions (for example, with Assured Workloads)
