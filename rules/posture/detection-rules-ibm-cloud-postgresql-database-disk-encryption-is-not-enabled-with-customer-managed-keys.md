# IBM Cloud PostgreSQL Database disk encryption is not enabled with customer managed keys
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_POSTGRESQL_DEPLOYMENT
Clouds: IBM_CLOUD
FID: 60000773
FType: IBM Cloud PostgreSQL Database disk encryption is not enabled with customer managed keys
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-postgresql-database-disk-encryption-is-not-enabled-with-customer-managed-keys

## Description

IBM Cloud Databases for PostgreSQL encrypts stored data at rest by default using keys that IBM manages. A deployment can instead use a customer managed root key held in Key Protect or Hyper Protect Crypto Services, whose CRN is then recorded in the deployment's platform options. This policy identifies PostgreSQL deployments whose disk encryption key CRN is empty, meaning disk encryption is not backed by a customer managed key. The check reports deployments where no key CRN is present. Without a customer managed key the account owner cannot revoke access to the stored data independently of the provider, cannot impose their own rotation schedule on the key protecting the database, and cannot produce a key usage audit trail under their own control. If the data must be rendered unreadable at short notice there is no key the owner can disable to accomplish it. Regulated workloads commonly require that the tenant hold sole authority over the key protecting personal or financial records, and provider-managed encryption cannot satisfy that requirement. As a remediation, create a root key in Key Protect or Hyper Protect Crypto Services, grant the Databases for PostgreSQL service authorisation to use it, and provision a new deployment with that key supplied as the disk encryption key, since the key cannot be attached to an existing deployment. Restore from backup into the new deployment and then retire the original.

## Remediation

Manual steps: IBM PostgreSQL Deployment - Manual remediation steps: PostgreSQL database disk encryption can be enabled with Customer managed keys only at the time of creation. Please use below link to provide PostgreSQL service to KMS service authorization if not authorized already; https://cloud.ibm.com/docs/cloud-databases?topic=cloud-databases-key-protect&interface=ui#granting-service-auth Please use below link to provision a KMS instance with a key to use for encryption if not provisioned: https://cloud.ibm.com/docs/key-protect?topic=key-protect-getting-started-tutorial#create-keys Please follow below steps to create a new PostgreSQL deployment from backup of vulnerable PostgreSQL deployment: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'Resource list', from the list of resources select PostgreSQL database reported in the alert. In the left navigation pane, navigate to 'Backups and restore', under 'Available Backups' section click on 'Create backup' to get latest backup of the database. Under 'Available Backups' tab, click on three dots on the right corner of a row containing latest backup and click on 'Restore backup'. On create a new Database for PostgreSQL from backup page, select all the configuration as per the requirement. Under 'Encryption' section, under 'KMS Instance' please select a KMS instance and a key from the instance to use for encryption. Click on 'Restore backup'. Please follow below steps to delete the reported database deployment : Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'Resource list'. Select your deployment. Next, by using the stacked three-dot menu icon , choose Delete from the drop list.
