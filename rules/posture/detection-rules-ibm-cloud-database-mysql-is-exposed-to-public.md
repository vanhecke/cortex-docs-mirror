# IBM Cloud Database MySQL is exposed to public
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_MYSQL_DEPLOYMENT
Clouds: IBM_CLOUD
FID: 60000775
FType: IBM Cloud Database MySQL is exposed to public
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-database-mysql-is-exposed-to-public

## Description

IBM Cloud Databases for MySQL can be reached through private endpoints that stay on the IBM Cloud private network, through public endpoints that are routable from the internet, or through both at once. The enable_public_endpoints setting controls whether the deployment publishes an internet-facing connection string that any client on the internet can attempt to reach. This policy identifies MySQL deployments that have public endpoints enabled. The check reads the deployment's endpoint configuration and reports every instance where internet-facing access has been turned on, regardless of whether a private endpoint is also available. A database that answers on the internet is continuously exposed to credential stuffing, brute force attempts and exploitation of any flaw in the database engine, with the stored data as the immediate prize rather than a stepping stone. Internet-wide scanning discovers managed database endpoints within minutes of their being published, so exposure is not theoretical, and an attacker who authenticates reaches the data directly without first needing a foothold inside the account. Public reachability also undermines network segmentation, because the database is no longer protected by the boundary that shields the rest of the workload. As a remediation, disable the public endpoint on the deployment and enable the private endpoint instead, then update application connection strings to the private hostname. Where access from outside the VPC is genuinely required, reach the private endpoint through a VPN or a bastion host rather than re-enabling public access.

## Remediation

Manual steps: IBM MySQL Deployment - Manual remediation steps: Refer to the IBM documentation to change the service endpoints from public to private https://cloud.ibm.com/docs/cloud-databases?topic=cloud-databases-service-endpoints
