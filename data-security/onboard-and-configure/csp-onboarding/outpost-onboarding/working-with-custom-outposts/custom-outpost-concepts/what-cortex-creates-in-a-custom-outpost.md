---
description: >-
  See the resources that Cortex Data Security creates and manages for you in a
  custom outpost on AWS, Azure, and GCP, both for the whole outpost and in each
  region.
tags:
  - cortex-data-security
---

# What Cortex creates in a custom outpost

In a custom outpost, Cortex Data Security creates and manages every resource that you do not supply yourself, with secure defaults. If you set **Outpost networking** to **Custom**, you supply only the network. Cortex Data Security creates the rest.

The Create Outpost wizard shows the same lists in the following places:

* **Global Settings:** Click the information icon next to the wizard title to see the resources that Cortex Data Security creates for the whole outpost.
* **Regional Settings:** If you set **Outpost networking** to **Custom**, click the information icon on a region card to see the resources that Cortex Data Security creates in that region.

## Resources for the whole outpost

Cortex Data Security creates the following resources once for each outpost. Scanning capabilities that are enabled by default are listed with the resources.

<details>

<summary>AWS</summary>

* **IAM roles and policies:** Cross-account trust and instance profiles.
* **Storage and compute:** S3 buckets, EC2 instances, and security groups.
* **VPC endpoints:** Private connectivity to AWS services.
* **Cloud tags:** Applied automatically to all resources.
* **Agentless disk scanning:** Enabled by default.
* **Registry scanning:** Enabled by default.
* **Serverless scanning:** Enabled by default.
* **Data security (DSPM):** Enabled by default.

</details>

<details>

<summary>Azure</summary>

* **Resource group:** A dedicated resource group for all outpost resources.
* **App registration and service principal:** Cross-tenant trust and federated identity credentials. If you bring your own app registration, Cortex Data Security uses yours instead.
* **User-assigned managed identities:** The agentless disk scanning, DSPM, registry, serverless, and proxy scanner identities. If you bring your own scanner managed identities, Cortex Data Security uses yours instead.
* **Custom role definitions and assignments:** The workload orchestrator role, the private endpoint role, and storage RBAC.
* **Cloud tags:** Applied automatically to all resources.
* **Agentless disk scanning:** Enabled by default.
* **Registry scanning:** Enabled by default.
* **Serverless scanning:** Enabled by default.
* **Data security (DSPM):** Enabled by default.

</details>

<details>

<summary>GCP</summary>

* **Service accounts:** The Cortex engine, agentless disk scanning, DSPM, registry, serverless, and proxy scanner identities.
* **IAM roles and bindings:** Custom roles for DSPM (BigQuery, Cloud SQL, Secret Manager, KMS, Bigtable, and Storage), and role bindings for all service accounts.
* **Pub/Sub topic and subscription:** Bucket communication notifications to Cortex Data Security.
* **Storage and compute:** Cloud Storage buckets and Compute Engine VMs.
* **VPC firewall rules:** Egress to Private Google Access and Cloud SQL, and rules scoped to the scanners.
* **Cloud labels:** Applied automatically to all resources.
* **Agentless disk scanning:** Enabled by default.
* **Registry scanning:** Enabled by default.
* **Serverless scanning:** Enabled by default.
* **Data security (DSPM):** Enabled by default.

</details>

## Resources in each region

If you set **Outpost networking** to **Custom**, Cortex Data Security creates the following resources in each region that you add, inside the network that you supply.

<details>

<summary>AWS</summary>

* **Communication S3 bucket**
* **SQS queue**
* **Scanner security group:** Egress only.
* **VPC endpoint security group**
* **S3 and DynamoDB VPC endpoints:** Enabled by default.
* **Data security artifact bucket:** Created if DSPM is enabled.

</details>

<details>

<summary>Azure</summary>

* **Storage accounts**
* **Communication storage container:** In a dedicated storage account.
* **Storage queue:** Notifications for blob-created events.
* **Event Grid system topic and subscription:** Blob-created notifications to the storage queue.
* **Network security group:** Scanner egress rules.
* **Application security groups:** The scanner, private endpoint, and proxy application security groups.
* **Key Vault:** Secrets storage for registry keys and proxy credentials.
* **Data security artifact container:** Enabled by default.

</details>

<details>

<summary>GCP</summary>

* **Communication Cloud Storage bucket:** Upload and download of scan results.
* **Storage notification:** Object-created events to the Pub/Sub topic.
* **Private Google Access routes:** Private connectivity to Google APIs.
* **Data security (DSPM) customer data bucket:** Created if DSPM is enabled.

</details>

## What's next?

When you know what Cortex Data Security creates, [plan your custom outpost](../plan-your-custom-outpost).
