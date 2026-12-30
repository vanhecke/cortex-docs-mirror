# Outpost scan concepts

Path: Cortex Cloud Outposts > Outpost scan concepts
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-outposts/outpost-scan-concepts
Products: cortex-cloud
Part: 2 of 3
### **Trust model**

For Cortex Cloud to be able to discover, ingest, and affect resources within your monitored cloud accounts, Cortex Cloud requires certain permissions on the monitored accounts. Instead of assigning that trust relationship directly to an identity controlled by Palo Alto Networks, the trust is assigned to an IAM role within the outpost. That is the role that will have a trust relationship with a Palo Alto Networks-controlled identity.

<figure><figcaption>**Diagram: Trust model**
</figcaption></figure>

| **CSP** | **Authentication mechanism** | **Long-lived secret held by PANW?** |
| --- | --- | --- |
| AWS | sts:AssumeRoleWithWebIdentity + External IDOIDC trust to PANW IdP.Per-call session token. |  |
| No |  |  |
| Azure | App registration / Managed Identity with OIDC federated credential to PANW IdP. Under BYOA, you provide the app registration; the mechanism is unchanged. For more information, see [Bring Your Own App (BYOA)](#bring-your-own-app-byoa). Per-call federated token. | No |
| GCP | Workload Identity Federation to customer-owned service account. No static SA key.Per-call token. |  |
| No |  |  |

This also means that a cloud account must be onboarded in the context of a specific outpost, and only that outpost can be used to access resources in that monitored account.

When a Cortex Cloud application needs to interact with the cloud provider in the context of a monitored account, the application leverages its own (fine-grained) workload identity to assume a role in the outpost account, and immediately assumes a role in the monitored account. That role can then access resources within that account.

[image: Trust model with Discovery]

### **General architecture**

Cortex Cloud Outpost scanning involves three distinct areas:

* **Monitored accounts:** Your cloud accounts that hold the workloads being scanned. Disk snapshots are created here and shared with a separate scanning environment; the raw data stays within your cloud.
* **Outpost:** A dedicated, single-tenant scanning environment in the same cloud provider and region as the monitored account. In outpost scan mode this is an account you own and operate.
* **Cortex Cloud:** The Palo Alto Networks-operated platform, running in a single Cortex region, that orchestrates scans and receives only metadata and findings.

<figure><figcaption>General architecture
</figcaption></figure>

> **Note:** **Note**:\
> While the architecture diagram above relies on Amazon Web Services (AWS) reference components, the design pattern is platform agnostic, and the underlying workflow and architectural pattern apply equally to Microsoft Azure and Google Cloud Platform (GCP).

Cortex Cloud reaches your environment only through your cloud provider's control-plane APIs, using short-lived, scoped credentials. It does not require you to open any inbound firewall rules and all interactions are initiated from within the outpost or through your CSP's control-plane APIs. Only metadata and findings are ever sent back to Cortex Cloud; the data itself is never transmitted.

### **Data security and residency**

Outposts are designed with regional symmetry in mind. The outpost comprises sets of regional resources, one set of resources per cloud region and per CSP (for example, AWS assets are scanned on AWS only). This allows us to scan data residing, for example, in Azure, **East US**, in that same region. The outpost is effectively a regional operation, multiplied for each region.

> **Note:** **Note**:\
> A regional approach also minimizes billing for cloud operations and resources, such as in cases where no operation is happening across regions that involve data transfer costs. Exceptions, for which there is a data transfer cost, include cases such as:
>
> **Note:** * Bucket-based communication with Cortex is cross-region and does incur additional data transfer costs.
> * Scans that required Internet access for asset-scanning, such as unmanaged registries, Snowflake, and Office 365, also incur additional data transfer costs.

Cortex Cloud runs in one region, also known as the Cortex region. This is the region where Palo Alto Networks stores customer Endpoint Detection and Response (EDR) data, scans metadata and more. (For general information, see [Data Security](https://cortex-docs.paloaltonetworks.com/data-security-documentation) and details about bringing your own keys.) Cortex Cloud only retrieves metadata, never data, from each region of each outpost (for example, in Azure, **East US**).

Data-at-rest used for scanning (such as disk snapshots) are always encrypted, at least as strongly as the original data set. Data encryption keys (DEKs) are never exposed to Palo Alto Networks.

When use cases require that data be re-encrypted, the key encryption keys (KEKs) used are owned by Palo Alto Networks. This re-encryption is a key-wrapping operation where the customer's key is encrypted by the Palo Alto Networks-owned key, not a full decryption and re-encryption of the data itself. This ensures that the snapshot data remains encrypted throughout the process. For more information, see [Data encryption at rest and in transit](#data-encryption-at-rest-and-in-transit). For an example of secure encryption, decryption, and re-encryption, see [Snapshot scanning](scanning-use-cases.md).

### **Scan operations**

Scanning is performed using ephemeral VMs. When Cortex Cloud determines that an operation needs to take place in an outpost, it schedules a VM to be executed in the correct region based on locale and cost.

That VM is based on a hardened image, and the image is continuously assessed and patched for significant vulnerabilities. Typically, a VM executes for less than an hour, then terminates. Any terminated (or unused) resources are promptly removed from the outpost. Furthermore, no PANW process logs into a scanner VM because there is no interactive access.

> **Note:** **Note**:\
> Keep in mind that some DSPM scanning operations may take a day or more.

Outposts support the following major security scanning domains:

* **Cloud Workload Protection (CWP):** Vulnerability management and threat protection for cloud workloads. Includes agentless disk scanning, registry scanning, and serverless scanning.
* **Data Security Posture Management (DSPM):** Data classification and privacy assessment.

The specific scanning process varies depending on the asset type.

Examples:

* For [data scanning with DSPM](scanning-use-cases.md), Cortex uses an outpost’s read-only permissions to either create a disk snapshot or export data, instead of scanning the live data.
* For [Agentless Disk Scanning (ADS)](scanning-use-cases.md), the encrypted snapshots are available to the outpost for scanning.
* For [registry scanning](scanning-use-cases.md), the scanner pulls images from the monitored account into the scanner VM in the outpost account.
* For [external (“non-cloud-native”) registry scanning](https://docs-cortex.paloaltonetworks.com/r/Cortex-CLOUD/Cortex-Cloud-Posture-Management-Documentation/Overview-of-container-registry-scanning), the scanner VM requires secure external networking (egress traffic) to pull images from the registry that is hosted outside of the customer's monitored cloud environment.

When employing outpost scanning, for all these methods, only the metadata and findings are sent to Cortex Cloud for review and action; the actual data is never transmitted.

Also, Cortex only scans data; it does not execute the data.

### **Communication buckets and Blob containers**

The scanner VMs never communicate directly with the Cortex Cloud. In fact, they usually don’t communicate with external services at all. Interactions between Cortex Cloud and the outpost generally happen through what we call the “communication bucket” (or Blob container for Azure). This bucket stores only configuration, metadata, findings, logs, and metrics—never your data.

> **Note:** **Note**:\
> In certain situations, for example, when scanning a SaaS service, external access might be needed to reach the scanned asset(s)/component(s). However, even in these cases, bucket-based communication, as a pattern of the interaction between our SaaS and the outpost/scanner VMs, is preserved.

VMs being scheduled inside the outposts are bootstrapped based on a cloud-init script, and fetch any configuration and policy needed from the regional communication bucket, via a private service connection inside the virtual network. This configuration information is published onto the buckets by the Cortex Cloud SaaS prior to launching of VMs.

Scanner VMs run in a VPC using private IPs wherever possible. They are deployed within a dedicated subnet of the outpost VPC. This means they reside in private subnets.

During the lifetime of the VM, any scan results (which include metadata, findings, logs, and metrics) are uploaded to the communication bucket. Scanner VMs have no direct public access.

Cortex Cloud is notified about newly uploaded objects in the bucket via the event notification system, and is able to fetch and process them in a timely manner. Additionally, we use this pattern to ship logs and metrics to Cortex Cloud.

The bucket is configured with a 7-day retention period, and furthermore, Cortex Cloud does not have permissions to delete objects from the bucket. This allows you to review all objects shared over the bucket, providing full transparency, and auditability.

The bucket is encrypted. For more information, see [Data Encryption At Rest and In Transit](#data-encryption-at-rest-and-in-transit).

[image: Bucket- and blob-based communications]

### **Artifact bucket or Blob container**

In some scanning use cases, the cloud provider does not support exposing a copy of your data to be shared across account boundaries via a control plane API. For instance, to get read access to a database running in a monitored account, while accessing it from an outpost, we need to export the database content to a file, make that file available to the outpost, and pull it down to a scanner to be analyzed.

For those use cases, we have a second regional container called an “artifact bucket” (or Blob container) that contains your data. Objects that are uploaded to this bucket are [encrypted at rest and in transit](#data-encryption-at-rest-and-in-transit), and they are deleted as soon as the analysis of the data is completed. Some of the data operations are triggered from Cortex Cloud, however it doesn’t have any read permissions on that bucket. Only the scanner VM IAM roles have read permissions on this bucket.

Different methods are used to prepare the data for analysis, depending on the database's architecture. In some cases, a direct export is required, while in others, a snapshot is created and queried. The results of these scans are then stored in the artifact bucket for the outpost to process. You can learn more about these methods for preparing the data for analysis in the [Data Security Posture Management (DSPM)](scanning-use-cases.md) flow below.

### **Scanner access to cloud resources**

Scanner VMs have a workload identity component, using an instance profile, or similar, to assign the VMs specific permissions. These permissions allow the scanner to access cloud services, usually running in monitored accounts, via private endpoints. One of the roles in the monitored account establishes this trust relationship in the Scanner IAM role. These trust relationships ensure the scanner can securely access the relevant assets for all supported domains, including disk snapshots for vulnerability and misconfiguration checks, container images for registry scans, serverless functions for code review, and object storage for data classification.

The outpost spins up these VMs as scanners when needed from the same hardened image. However, each scanner has its own dedicated purpose, its own set of permissions, and its own network access; some are for registry scanning, some are for disk scanning, and so on. So, for example, registry scanners do not have access to disk volumes.

In addition to disk analysis for Cloud Workload Protection (CWP), the outpost uses these ephemeral VMs to scan jobs for other services:

* For Agentless Disk Scanning (ADS), the VM accesses securely shared snapshot volumes from the monitored account.
* For Registry Scanning, the VM securely pulls container images from the monitored repository.
* For Serverless Scanning, the VM retrieves and analyzes serverless function code and configurations.
* For Data Security Posture Management (DSPM), the VM processes data copies and exports from cloud storage services to perform classification.

The termination of the VM after job completion applies universally to all these scanning operations. When scanning and analysis are complete, the scanner VM is deleted to maintain a clean security posture.

Scanner VMs are spun up at runtime using a dynamic selection strategy to determine VM family, type, and size based on the needs of the scanner.

Cortex attempts to use spot instances where available for additional savings. The system also queries for spot eviction history rates to aid in dynamically selecting the best VM size.

The scanner orchestration takes into account the expected runtime of the scan and cloud economics. For example:

* DSPM scans usually run for several hours so they are scheduled on “on demand” instances, preventing them from being interrupted.
* ADS scans attempt to leverage spot instances when available and fall back to “on demand” instances when spot capacity is insufficient.

The scaling strategy for scanner VMs is event-driven and based on creating ephemeral instances on demand, rather than using a traditional autoscaling group that maintains a persistent set of VMs. The system "scales" by creating as many individual VMs as are needed for the concurrent scanning workload, and automatically "scales down" by terminating them as soon as their work is done.

