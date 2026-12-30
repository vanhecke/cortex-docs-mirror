# What Cortex creates in a custom outpost

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Outpost onboarding > Working with custom outposts > Custom outpost concepts > What Cortex creates in a custom outpost
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-outpost-concepts/what-cortex-creates-in-a-custom-outpost
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-outpost-concepts/what-cortex-creates-in-a-custom-outpost
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-outpost-concepts/what-cortex-creates-in-a-custom-outpost
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-outpost-concepts/what-cortex-creates-in-a-custom-outpost
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-outpost-concepts/what-cortex-creates-in-a-custom-outpost
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam, data-ingestion, onboarding
Summary: See the resources that Cortex XSIAM creates and manages for you in a custom outpost on AWS, Azure, and GCP, both for the whole outpost and in each region.

In a custom outpost, Cortex XSIAM creates and manages every resource that you do not supply yourself, with secure defaults. If you set **Outpost networking** to **Custom**, you supply only the network. Cortex XSIAM creates the rest.

The Create Outpost wizard shows the same lists in the following places:

* **Global Settings:** Click the information icon next to the wizard title to see the resources that Cortex XSIAM creates for the whole outpost.
* **Regional Settings:** If you set **Outpost networking** to **Custom**, click the information icon on a region card to see the resources that Cortex XSIAM creates in that region.

## Resources for the whole outpost

Cortex XSIAM creates the following resources once for each outpost. Scanning capabilities that are enabled by default are listed with the resources.

**AWS**

* **IAM roles and policies:** Cross-account trust and instance profiles.
* **Storage and compute:** S3 buckets, EC2 instances, and security groups.
* **VPC endpoints:** Private connectivity to AWS services.
* **Cloud tags:** Applied automatically to all resources.
* **Agentless disk scanning:** Enabled by default.
* **Registry scanning:** Enabled by default.
* **Serverless scanning:** Enabled by default.
* **Data security (DSPM):** Enabled by default.

**Azure**

* **Resource group:** A dedicated resource group for all outpost resources.
* **App registration and service principal:** Cross-tenant trust and federated identity credentials. If you bring your own app registration, Cortex XSIAM uses yours instead.
* **User-assigned managed identities:** The agentless disk scanning, DSPM, registry, serverless, and proxy scanner identities. If you bring your own scanner managed identities, Cortex XSIAM uses yours instead.
* **Custom role definitions and assignments:** The workload orchestrator role, the private endpoint role, and storage RBAC.
* **Cloud tags:** Applied automatically to all resources.
* **Agentless disk scanning:** Enabled by default.
* **Registry scanning:** Enabled by default.
* **Serverless scanning:** Enabled by default.
* **Data security (DSPM):** Enabled by default.

**GCP**

* **Service accounts:** The Cortex engine, agentless disk scanning, DSPM, registry, serverless, and proxy scanner identities.
* **IAM roles and bindings:** Custom roles for DSPM (BigQuery, Cloud SQL, Secret Manager, KMS, Bigtable, and Storage), and role bindings for all service accounts.
* **Pub/Sub topic and subscription:** Bucket communication notifications to Cortex XSIAM.
* **Storage and compute:** Cloud Storage buckets and Compute Engine VMs.
* **VPC firewall rules:** Egress to Private Google Access and Cloud SQL, and rules scoped to the scanners.
* **Cloud labels:** Applied automatically to all resources.
* **Agentless disk scanning:** Enabled by default.
* **Registry scanning:** Enabled by default.
* **Serverless scanning:** Enabled by default.
* **Data security (DSPM):** Enabled by default.

## Resources in each region

If you set **Outpost networking** to **Custom**, Cortex XSIAM creates the following resources in each region that you add, inside the network that you supply.

**AWS**

* **Communication S3 bucket**
* **SQS queue**
* **Scanner security group:** Egress only.
* **VPC endpoint security group**
* **S3 and DynamoDB VPC endpoints:** Enabled by default.
* **Data security artifact bucket:** Created if DSPM is enabled.

**Azure**

* **Storage accounts**
* **Communication storage container:** In a dedicated storage account.
* **Storage queue:** Notifications for blob-created events.
* **Event Grid system topic and subscription:** Blob-created notifications to the storage queue.
* **Network security group:** Scanner egress rules.
* **Application security groups:** The scanner, private endpoint, and proxy application security groups.
* **Key Vault:** Secrets storage for registry keys and proxy credentials.
* **Data security artifact container:** Enabled by default.

**GCP**

* **Communication Cloud Storage bucket:** Upload and download of scan results.
* **Storage notification:** Object-created events to the Pub/Sub topic.
* **Private Google Access routes:** Private connectivity to Google APIs.
* **Data security (DSPM) customer data bucket:** Created if DSPM is enabled.

## What's next?

When you know what Cortex XSIAM creates, [plan your custom outpost](../plan-your-custom-outpost.md).
