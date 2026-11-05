---
description: >-
  List of IBM Cloud roles, access policies, and permissions that Cortex XSIAM
  requests during onboarding to enable continuous monitoring of your IBM Cloud
  account.
---

# IBM Cloud provider permissions

When you onboard IBM Cloud with the onboarding wizard, Cortex XSIAM requests only the read-only access it needs for discovery and permissions analysis, following the principle of least privilege. IBM Cloud onboarding is performed at the account scope with a single Terraform authentication template. The template creates a read-only service ID, assigns it built-in and custom roles through access policies, and creates an API key for it.

Permissions fall into the following categories:

* **Required for all onboarding:** Base and Discovery Engine permissions. These provide the asset visibility and identity analysis that all Cortex XSIAM features depend on, and you can't deselect them.
* **Conditional upon selected capabilities:** Not currently applicable. Additional capabilities aren't currently supported for IBM Cloud. For details, see [Capabilities not currently supported](#capabilities-not-currently-supported).

The following reference tables are organized by identity, access policy, and custom role, with the IBM Cloud actions that Cortex XSIAM requests and their purpose:

* [Base (including Discovery Engine)](#base-including-discovery-engine)
* [Capabilities not currently supported](#capabilities-not-currently-supported)

## Base (including Discovery Engine)

Base and Discovery Engine permissions are the mandatory access policies required to onboard your IBM Cloud account to Cortex XSIAM. They provide read-only inventory of IBM Cloud resources (Discovery) and read-only analysis of IAM identities and access policies (Base).

{% hint style="warning" %}
**Important:** The Base and Discovery Engine capabilities are mandatory. Cortex XSIAM deploys them automatically when you onboard an IBM Cloud account. This onboarding includes no other capabilities.
{% endhint %}

### Cortex XSIAM service ID: `cortex-{suffix}-service-id`

This IBM Cloud service ID is the identity that Cortex XSIAM authenticates as. Cortex XSIAM uses an API key for the service ID, which it stores encrypted. The service ID has only Viewer and Reader roles and read-only custom roles. It has no permission to create, change, or delete your resources.

|                   |                                                                                                                                                                             |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Created when      | Account onboarding only.                                                                                                                                                    |
| Assigned to       | Cortex XSIAM, through the service ID API key that you provide when you manually connect the cloud instance.                                                                 |
| Assignment scope  | IBM Cloud account.                                                                                                                                                          |
| Used by           | Cortex XSIAM asset discovery to read resource configuration, and Cortex XSIAM permissions analysis to read users, access groups, service IDs, access policies, and roles.   |
| Regional scope    | All supported IBM Cloud regions for resource discovery. Global for IAM resources.                                                                                           |
| Resources created | Service ID, API key (`cortex-{suffix}-api-key`, plus `cortex-{suffix}-api-key-2` after the first rotation), custom roles, access policies, and user tags on the service ID. |

### Access policies

The template assigns the following access policies to the service ID. Each policy assigns built-in roles, custom roles, or both, to the service ID on a specific IBM Cloud service or resource type.

| Access policy target                        | Roles                           | Purpose                                                                                                                                                                                                                                                                                                                        |
| ------------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| All IAM-enabled services in the account     | Viewer, Reader                  | Read the configuration and metadata of resources across all IAM-enabled services in the account. Cortex XSIAM uses this for asset discovery and security posture assessment. The Viewer and Reader roles are read-only, and can't change any resource or read the data stored in your resources beyond configuration metadata. |
| Resource groups                             | Viewer                          | Read resource groups in the account. Cortex XSIAM uses this to map resources to their resource groups for asset inventory.                                                                                                                                                                                                     |
| IAM Access Management service, custom roles | Viewer                          | Read the custom roles defined in the account. Cortex XSIAM uses this to evaluate the actions that custom roles grant for permissions analysis.                                                                                                                                                                                 |
| IAM Access Groups service                   | Viewer                          | Read access groups and their members and policies. Cortex XSIAM uses this for identity inventory and permissions analysis.                                                                                                                                                                                                     |
| IAM Identity service                        | Viewer, `CortexIamRole{SUFFIX}` | Read service IDs, trusted profiles, and API key metadata, plus the identity reports and MFA status that the custom role grants. Cortex XSIAM uses this for identity posture assessment.                                                                                                                                        |
| User Management service                     | Viewer                          | Read the users in the account. Cortex XSIAM uses this for identity inventory and permissions analysis.                                                                                                                                                                                                                         |
| Activity Tracker Event Routing service      | Viewer                          | Read Activity Tracker targets and routes. Cortex XSIAM uses this to verify that audit events are routed and retained.                                                                                                                                                                                                          |
| Key Protect service                         | `CortexKmsRole{SUFFIX}`         | Read Key Protect policies and governance configuration through the custom role.                                                                                                                                                                                                                                                |
| Secrets Manager service                     | `CortexSmRole{SUFFIX}`          | List secrets and read secret policies through the custom role.                                                                                                                                                                                                                                                                 |
| Support Center service                      | Viewer                          | Read support case metadata in the account. Cortex XSIAM uses this to complete the inventory of account-level configuration.                                                                                                                                                                                                    |
| Cloud Object Storage service                | `CortexCosRole{SUFFIX}`         | Read bucket security configuration through the custom role.                                                                                                                                                                                                                                                                    |

### Custom roles

The template creates the following custom roles where no built-in IBM Cloud role grants only the read access that Cortex XSIAM needs. Each custom role contains only read actions. The action set of each role is distinct, so the roles can be created in accounts that already contain read-only roles from other vendors.

In the role names, `{SUFFIX}` is the cloud instance suffix in uppercase, without hyphens or other non-alphanumeric characters.

#### `CortexKmsRole{SUFFIX}` (Key Protect)

This custom role lets Cortex XSIAM read key management policies and governance configuration in Key Protect. It can't read, use, or change your keys.

| Permission                  | Purpose                                                                                                                                                               |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `kms.instancepolicies.read` | Read Key Protect instance policies. Cortex XSIAM uses this to assess key management controls, such as dual authorization and allowed networks, at the instance level. |
| `kms.policies.read`         | Read Key Protect key policies, such as rotation policies. Cortex XSIAM uses this to verify that keys rotate as your encryption governance requires.                   |
| `kms.governance.configread` | Read Key Protect governance configuration. Cortex XSIAM uses this to verify key management controls across the instance.                                              |

#### `CortexSmRole{SUFFIX}` (Secrets Manager)

This custom role lets Cortex XSIAM list secrets and read secret policies in Secrets Manager. It can't read secret values.

| Permission                            | Purpose                                                                                                                                                                                   |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `secrets-manager.secret-policies.get` | Read Secrets Manager secret policies, such as rotation policies. Cortex XSIAM uses this to evaluate whether secrets rotate as your security policy requires.                              |
| `secrets-manager.secrets.list`        | List secrets and their metadata. Cortex XSIAM uses this to inventory secrets for security posture assessment. This action returns secret metadata only, and doesn't return secret values. |

#### `CortexIamRole{SUFFIX}` (IAM Identity)

This custom role lets Cortex XSIAM read identity activity reports, MFA status, and service ID details.

| Permission                    | Purpose                                                                                                                                                                                                                             |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `iam-identity.report.create`  | Generate an IAM Identity activity report for the account. Cortex XSIAM uses the report to identify inactive identities and unused API keys. Generating a report doesn't change any identity, key, or access policy in your account. |
| `iam-identity.report.get`     | Read IAM Identity activity reports. Cortex XSIAM uses this to retrieve the reports it generates for identity and access analysis.                                                                                                   |
| `iam-identity.mfa-status.get` | Read the MFA enrollment status of users. Cortex XSIAM uses this to assess multi-factor authentication posture across the account.                                                                                                   |
| `iam-identity.serviceid.get`  | Read service ID details. Cortex XSIAM uses this for identity inventory and permissions analysis of service IDs.                                                                                                                     |

#### `CortexCosRole{SUFFIX}` (Cloud Object Storage)

This custom role lets Cortex XSIAM read the security configuration of Cloud Object Storage buckets. It can't read or change the objects stored in your buckets.

| Permission                                              | Purpose                                                                                                                           |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `cloud-object-storage.bucket.list_bucket_crn`           | List bucket CRNs. Cortex XSIAM uses this to inventory Cloud Object Storage buckets for asset discovery.                           |
| `cloud-object-storage.bucket.get_firewall`              | Read bucket firewall rules. Cortex XSIAM uses this to assess network access restrictions on buckets.                              |
| `cloud-object-storage.bucket.get_activity_tracking`     | Read bucket activity tracking configuration. Cortex XSIAM uses this to verify that bucket access is logged for auditing.          |
| `cloud-object-storage.bucket.get_metrics_monitoring`    | Read bucket metrics monitoring configuration. Cortex XSIAM uses this to verify observability of bucket usage.                     |
| `cloud-object-storage.bucket.get_protection_management` | Read bucket protection management settings, such as retention and immutability. Cortex XSIAM uses this to assess data protection. |
| `cloud-object-storage.bucket.get_versioning`            | Read bucket versioning status. Cortex XSIAM uses this to assess data protection and recoverability.                               |

## Capabilities not currently supported

The following Cortex XSIAM capabilities aren't currently supported for IBM Cloud onboarding. Cortex XSIAM requests no permissions for these capabilities:

* Agentless disk scanning (ADS)
* Data security posture management (DSPM)
* Audit logs and flow logs (log collection)
* Registry scanning
* Serverless scanning
* Automation (auto-remediation)

If these capabilities become available for IBM Cloud in a future release, the additional roles and access policies will be documented in dedicated sections of this page.
