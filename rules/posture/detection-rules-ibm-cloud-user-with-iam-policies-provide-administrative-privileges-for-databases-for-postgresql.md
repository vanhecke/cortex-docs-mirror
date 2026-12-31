# IBM Cloud user with IAM policies provide administrative privileges for Databases for PostgreSQL service
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_POLICY; IBM_IAM_USER
Clouds: IBM_CLOUD
FID: 60000793
FType: IBM Cloud user with IAM policies provide administrative privileges for Databases for PostgreSQL service
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-user-with-iam-policies-provide-administrative-privileges-for-databases-for-postgresql

## Description

Users holding the 'Administrator' role for the Databases for PostgreSQL service can alter, back up, restore, and delete database deployments together with the data they contain. An access policy that grants a user 'Administrator' on Databases for PostgreSQL without narrowing the scope to a resource group or service instance gives that person control of the deployment rather than merely the ability to query it. User accounts are reached through credentials that can be phished, reused across sites, or left active after someone changes role, so an attacker who takes over the account can change connection allowlists, mint new database credentials, or destroy the instance outright. Managed database deployments usually hold the most sensitive records an application owns. Administrative access permits bulk extraction through a restored backup, silent modification of rows that downstream reporting depends on, and deletion of both the data and the automated backups that would otherwise allow recovery. Assign users the least privileged role that supports their work, separating the operational role that manages a deployment from the credentials used to read and write rows, and scope each policy to a single instance or resource group. Grant elevated access through a group whose membership is reviewed on a fixed cadence, enforce multifactor authentication, and remove policies promptly when a user changes role or leaves.

## Remediation

Manual steps: IBM IAM User, IBM IAM Policy - Manual remediation steps: Log in to the IBM Cloud console. In the IBM Cloud console, click 'Manage' on the title bar > 'Access (IAM)', click on 'Users' in the left panel. Select the user which is reported and you want to edit access for. Go to 'Access' tab and under the 'Access policies' section> Click on three dots on the right corner of a row for the policy which is having Administrator permission on 'Databases for PostgreSQL' service. Click on Remove OR Edit to assign limited permission to the policy. Review the policy details that you're about to Edit/Remove, and confirm by clicking Save/Remove.
