# IBM Cloud Service ID with IAM policies provide administrative privileges for Databases for PostgreSQL service
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_POLICY; IBM_IAM_SERVICE_ID
Clouds: IBM_CLOUD
FID: 60000805
FType: IBM Cloud Service ID with IAM policies provide administrative privileges for Databases for PostgreSQL service
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-service-id-with-iam-policies-provide-administrative-privileges-for-databases-for

## Description

Service IDs holding the 'Administrator' role for the Databases for PostgreSQL service can alter, back up, restore, and delete database deployments together with the data they contain. Service IDs authenticate applications and automation rather than people, and an access policy that grants 'Administrator' on Databases for PostgreSQL without narrowing the scope to a resource group or service instance gives the holder control of the deployment rather than merely the ability to query it. Service ID credentials are long-lived and frequently embedded in pipelines and container images, so a leaked key lets an adversary change connection allowlists, mint new database credentials, or destroy the instance outright. Managed database deployments usually hold the most sensitive records an application owns. Administrative access permits bulk extraction through a restored backup, silent modification of rows that downstream reporting depends on, and deletion of both the data and the automated backups that would otherwise allow recovery. Grant service IDs only the roles their workload needs, separating the operational role that manages a deployment from the credentials an application uses to read and write rows, and scope each policy to a single instance or resource group. Review service ID policies on a fixed cadence, rotate API keys, and remove identities that no longer serve an active workload.

## Remediation

Manual steps: IBM IAM Service ID, IBM IAM Policy - Manual remediation steps: Log in to the IBM Cloud console. In the IBM Cloud console, click 'Manage' on the title bar > 'Access (IAM)', click on 'Service IDs' in the left panel. Select the Service ID which is reported and you want to edit access for. Under the 'Access' tab, go to the 'Access policies' section > Click on three dots on the right corner of a row for the policy, which has administrator permission on 'Databases for PostgreSQL' service. Click on Remove OR Edit to assign limited permission to the policy. Review the policy details that you're about to Edit/Remove, and confirm by clicking Save/Remove.
