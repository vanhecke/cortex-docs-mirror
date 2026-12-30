# Azure

Path: Cloud Onboarding Templates > Azure
Source: https://cortex-docs.paloaltonetworks.com/cloud-onboarding-template-releases/cloud-onboarding-templates-azure-rn
Products: cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-xsiam
## 2026-10-20

### ARM

#### GENERAL

* Added an option to skip tenant approval, with the service principal created automatically.
* Removed invalid permissions from the onboarding role, including an invalid Azure Front Door endpoint read permission.
* Removed unused permissions from the onboarding role.
* Separated the compliance policy from the base onboarding. It is now deployed only when Agentless Disk Scanning, DSPM, Kubernetes Security, or Key Vault asset discovery is enabled, and is no longer deployed for Entra ID only onboarding (organization and account group onboarding only).

#### DISCOVERY

* Removed Key Vault access from standard asset discovery; Key Vault discovery is now a separate, opt-in capability.

#### ADS

* Narrowed the snapshot write permission to the scanning resource group, and broadened disk read access so snapshots can be copied.

#### DSPM

* Added discovery of self-managed databases (MongoDB, MySQL, MariaDB, SQL Server, and PostgreSQL) (Cloud-scan deployments only).
* Fixed the scan interval for Azure Disks to match other data stores for account onboarding (Cloud-scan deployments only).

#### REGISTRY

* Registry scanning permissions can now be granted once at the management group instead of being applied to every subscription through the compliance policy.

#### SERVERLESS

* Serverless scanning permissions can now be granted once at the management group instead of being applied to every subscription through the compliance policy.

#### AUTOMATION

* Added permissions for automation covering network firewalls, WAF and IP groups, Resource Graph, Log Analytics, SQL and PostgreSQL, AKS, and compute and storage management; account onboarding also gains data access to blobs, file shares, table entities, and Log Analytics queries.
* Automation permissions can now be granted once at the management group instead of in every subscription.

#### DISCOVERY_KEY_VAULT

* Added Key Vault asset discovery as a separate, opt-in capability.

### Terraform

#### GENERAL

* Added an option to skip tenant approval, with the service principal created automatically.
* Removed unused permissions from the onboarding role.
* Removed invalid permissions from the onboarding role, including an invalid Azure Front Door endpoint read permission (account onboarding only).
* Separated the compliance policy from the base onboarding. It is now deployed only when Agentless Disk Scanning, DSPM, Kubernetes Security, or Key Vault asset discovery is enabled, and is no longer deployed for Entra ID only onboarding (organization and account group onboarding only).

#### DISCOVERY

* Removed Key Vault access from standard asset discovery; Key Vault discovery is now a separate, opt-in capability.

#### ADS

* Narrowed the snapshot write permission to the scanning resource group, and broadened disk read access so snapshots can be copied.
* Added creation of an image gallery for account onboarding.

#### DSPM

* Added discovery of self-managed databases (MongoDB, MySQL, MariaDB, SQL Server, and PostgreSQL) (Cloud-scan deployments only).

#### REGISTRY

* Registry scanning permissions can now be granted once at the management group instead of being applied to every subscription through the compliance policy.

#### SERVERLESS

* Serverless scanning permissions can now be granted once at the management group instead of being applied to every subscription through the compliance policy.

#### AUTOMATION

* Added permissions for automation covering network firewalls, WAF and IP groups, Resource Graph, Log Analytics, SQL and PostgreSQL, AKS, and compute and storage management; account onboarding also gains data access to blobs, file shares, table entities, and Log Analytics queries.

#### DISCOVERY_KEY_VAULT

* Added Key Vault asset discovery as a separate, opt-in capability (account onboarding only).
