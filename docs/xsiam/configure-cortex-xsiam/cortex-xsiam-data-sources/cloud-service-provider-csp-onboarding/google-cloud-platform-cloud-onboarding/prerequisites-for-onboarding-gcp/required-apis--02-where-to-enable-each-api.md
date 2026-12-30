# Required APIs

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Google Cloud Platform onboarding > Prerequisites for onboarding GCP > Required APIs
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/prerequisites-for-onboarding-gcp/required-apis
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/prerequisites-for-onboarding-gcp/required-apis
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/prerequisites-for-onboarding-gcp/required-apis
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/prerequisites-for-onboarding-gcp/required-apis
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/prerequisites-for-onboarding-gcp/required-apis
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Part: 2 of 4

### Where to enable each API

Enabling an API is a per-project action in GCP. There is no organization-level or folder-level equivalent. Even when you onboard a whole organization, each individual project still decides for itself whether a given API is on or off.

This means you cannot satisfy the requirements below by enabling everything in one place. Cortex XSIAM uses two distinct kinds of GCP project, and each one needs a different set of APIs:

| Scope | What it refers to | What breaks if APIs are missing |
| --- | --- | --- |
| **Service account project** | The single GCP project that hosts the Cortex XSIAM service account created during onboarding. This is the project you supply as the hosting project in the onboarding template. | Onboarding fails outright, or the connector cannot authenticate, enumerate your hierarchy, or deliver audit logs. |
| **Scanned projects** | Every GCP project inside the onboarded scope. For an organization, this is every project under the organization, including projects added later. For a folder, every project under that folder. | Onboarding appears to succeed, but assets in the affected projects are silently missing from your inventory. |

The second failure mode is the one to watch for. A project with a disabled API does not produce an error during onboarding. Instead, some or all of the project's assets are missing from your asset inventory, so the gap is easy to miss.

We recommend creating the Cortex XSIAM service account in a dedicated GCP project rather than in a project that runs production workloads. GCP applies API quotas per project, and a dedicated project keeps Cortex XSIAM's API traffic from competing with your own services for quota.

#### **Core APIs**

Enable core APIs on the service account project and on every scanned project. These four APIs are the foundation of GCP asset discovery. Enable each one on the service account project and on every project within the onboarded scope. If one of these APIs is disabled on a project, Cortex XSIAM discovers fewer assets in that project, or none.

| API | Purpose | Why every scanned project needs it |
| --- | --- | --- |
| [cloudasset.googleapis.com](https://docs.cloud.google.com/asset-inventory/docs/reference/rest) | Cloud Asset Inventory. The primary mechanism Cortex XSIAM uses to export and search GCP resource metadata and IAM policies. | Cortex XSIAM queries Cloud Asset Inventory for each project. If the Cloud Asset API is disabled on a project, Cortex XSIAM cannot collect the asset types that depend on it in that project, and no error is raised. See the following table for the affected asset types. |
| [cloudresourcemanager.googleapis.com](https://docs.cloud.google.com/resource-manager/reference/rest) | Cloud Resource Manager. Reads the organization, folder, and project hierarchy. | Cortex XSIAM reads your organization, folder, and project hierarchy to find the projects in the onboarded scope and to attach each discovered asset to its project. If Cortex XSIAM cannot read the hierarchy, it cannot discover the projects under it. |
| [serviceusage.googleapis.com](https://docs.cloud.google.com/service-usage/docs/reference/rest) | Service Usage. Reports which APIs are enabled on a project. | Cortex XSIAM uses Service Usage to collect the services enabled on each project. This API also manages the quota that Cortex XSIAM API calls consume. |
| [iam.googleapis.com](https://docs.cloud.google.com/iam/docs/reference/rest) | Identity and Access Management. Reads roles, service accounts, and workload identity configuration. | Cortex XSIAM uses the IAM API to collect roles and service accounts in each project. If the IAM API is disabled on a project, identity and entitlement findings for that project are incomplete. |

If the Cloud Asset API is disabled on a project, Cortex XSIAM still discovers the assets that it collects through their own service APIs, such as Cloud Storage buckets and Compute Engine instances. The following table lists the asset types that depend on the Cloud Asset API.

| Dependency | Asset types | Effect when the Cloud Asset API is disabled |
| --- | --- | --- |
| Full | BigQuery datasets and tables, Cloud KMS key rings and crypto keys | Cortex XSIAM does not discover these assets in the project. |
| IAM policy enrichment only | Compute Engine VM instances, Cloud Run services, Dataproc clusters, BigQuery datasets | Cortex XSIAM discovers these assets, but without their IAM policies. Identity and entitlement findings for these assets are incomplete. |

> **Note:** **Note**: Enabling the Cloud Asset API on every scanned project is required even for organization-level onboarding. Enabling it ensures that Cortex XSIAM discovers all supported asset types and their IAM policies in every project. Without it, Cortex XSIAM does not discover the asset types listed in the table above.

#### Connector APIs

Enable connector APIs on the service account project only. These APIs support the Cortex XSIAM connector infrastructure itself. They are only needed in the project that hosts the service account.

| API | Purpose | Required for |
| --- | --- | --- |
| [logging.googleapis.com](https://docs.cloud.google.com/logging/docs/reference/v2/rest?rep_location=global) | Cloud Logging. Backs the organization-level log sink that forwards audit log activity. | Audit log collection |
| [pubsub.googleapis.com](https://docs.cloud.google.com/pubsub/docs/reference/rest?rep_location=global) | Cloud Pub/Sub. Hosts the topic and subscription that receive audit log events from the sink. | Audit log collection |
| [storage.googleapis.com](https://docs.cloud.google.com/storage/docs/apis) | Cloud Storage. Receives Cloud Asset Inventory exports before Cortex XSIAM ingests them. | Asset inventory collection |

> **Note:** **Note**: The onboarding Terraform template creates the log sink at the organization level with child inclusion enabled, and routes every project's audit logs to a single Pub/Sub topic in the service account project. You do not need to enable Cloud Logging or Pub/Sub on individual scanned projects for audit log collection.

#### Service discovery APIs

Enable service discovery APIs on every scanned project that runs the service. Each API below lets Cortex XSIAM discover the resources of one GCP service. Enable an API on every project where that service is in use. If a project does not run a given service, that project does not need the corresponding API.

Enabling the full list on all projects is the simplest approach and guarantees coverage as your usage grows. Cortex XSIAM checks Service Usage first and skips collection for services that are not in use, so enabling an unused API adds no scanning overhead.

