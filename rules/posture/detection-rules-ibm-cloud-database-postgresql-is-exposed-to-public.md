# IBM Cloud Database PostgreSQL is exposed to public
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_POSTGRESQL_DEPLOYMENT
Clouds: IBM_CLOUD
FID: 60000776
FType: IBM Cloud Database PostgreSQL is exposed to public
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-database-postgresql-is-exposed-to-public

## Description

IBM Cloud Databases for PostgreSQL can be reached through private endpoints that remain on the IBM Cloud private network, through public endpoints routable from the internet, or through both at once. The enable_public_endpoints setting controls whether the deployment publishes an internet-facing connection string that any client on the internet may attempt to reach. This policy identifies PostgreSQL deployments that have public endpoints enabled. The check reads the endpoint configuration on each deployment and reports every instance where internet-facing access is turned on, regardless of whether a private endpoint is also available. A database answering on the internet is continuously exposed to credential stuffing, brute force attempts and exploitation of any flaw in the database engine, with the stored data as the immediate objective rather than a stepping stone. Internet-wide scanning discovers managed database endpoints within minutes of their being published, so the exposure is not theoretical, and an attacker who authenticates reaches the data directly without first needing a foothold inside the account. Public reachability also undermines network segmentation, because the database no longer sits behind the boundary protecting the rest of the workload. As a remediation, disable the public endpoint and enable the private endpoint instead, then update application connection strings to the private hostname. Where access from outside the VPC is genuinely required, reach the private endpoint through a VPN or bastion host rather than restoring public access.

## Remediation

Manual steps: IBM PostgreSQL Deployment - Manual remediation steps: Refer to the IBM documentation to change the service endpoints from public to private https://cloud.ibm.com/docs/cloud-databases?topic=cloud-databases-service-endpoints
