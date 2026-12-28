---
description: >-
  An outpost enables you to have security scans performed on infrastructure in a
  cloud account owned by you. Learn about outpost fundamentals and what to
  consider when planning your outpost.
tags:
  - cortex-data-security
---

# Outpost fundamentals and planning

This topic explains the fundamentals for planning and deploying outpost infrastructure.

{% hint style="warning" %}
**Important**: While outposts provide maximum control over the scanning environment, cloud scan mode is the recommended default for most organizations.
{% endhint %}

## When to choose outpost scan

Cloud scan offers lower operational overhead, faster onboarding, and Palo Alto Networks assumes most of the associated cloud compute costs.

Outpost scan mode should typically only be reserved for specific architectural requirements or strict data residency constraints.

If you determine you do need outpost scanning, consider the following differences between the scan modes, which might impact your decision.

| Cloud Scan (Recommended)                                                                                                                                                                                                                    | Outpost Scan                                                                                                                                                                                                                                                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configure a managed outpost when there is sufficient trust between you and Cortex Data Security. Cortex accesses your environment more extensively and with less mediation.                                                                 | <p>Choose to deploy and manage your own outpost:<br></p><ul><li>If you operate in a high-regulated market with a healthy “mistrust” of vendors.</li><li>For compliance with certain regulations for which Cortex Data Security is not compliant “out of the box.”</li></ul><p>In these cases, you might prefer to keep your data within your own network boundary.</p> |
| Most of the cloud resources involved are charged to Palo Alto Networks instead of to you, so scan costs are reduced.                                                                                                                        | This mode requires additional cloud provider permissions and may incur additional cloud costs.                                                                                                                                                                                                                                                                         |
| Cortex-managed outposts require zero management from you.                                                                                                                                                                                   | Outposts incur some additional maintenance overhead. This includes securing the outpost, managing the necessary IAM roles and permissions, upgrading versions, and adjusting cloud provider quotas to meet workload demands. Actively manage your capacity and quotas to meet the workload requirements.                                                               |
| For DSPM, your actual data is accessible to Palo Alto Networks, not just metadata. Rest assured, your data are deleted after scanners have completed. Zero trust security is used to secure your data in Palo Alto Networks-owned accounts. | For DSPM, only metadata is accessible to Palo Alto Networks, not your actual data.                                                                                                                                                                                                                                                                                     |
| DSPM on SaaS (such as for Snowflake and Office 365) is currently supported only for cloud scan.                                                                                                                                             | DSPM on SaaS (such as for Snowflake and Office 365) is not supported for outpost scan.                                                                                                                                                                                                                                                                                 |
| Organizations cannot enforce strict Entra ID governance on outposts using the BYOA deployment model.                                                                                                                                        | Organizations with strict Entra ID governance requirements can deploy outposts using the BYOA model.                                                                                                                                                                                                                                                                   |

## Outpost security concepts and component handling

This section presents outpost-related concepts and a high-level overview of how outposts perform scanning on your resources and data without putting them at risk. For a deeper understanding, contact your Palo Alto Networks representative.

| Concept                                                 | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Trust model                                             | Cortex Data Security interacts with your environment via dedicated IAM roles within the outpost. This establishes a secure trust relationship that adheres to the principle of least privilege.                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Data security and residency                             | Outposts utilize a regionally symmetric architecture, processing data locally within the same cloud region and provider where it resides. Only metadata is ever sent back to Cortex Data Security.                                                                                                                                                                                                                                                                                                                                                                                                              |
| Scan operations                                         | Scanning is performed by task-specific, ephemeral VMs built from hardened and continuously patched images. These instances are automatically terminated and all temporary resources are purged immediately after a scan completes.                                                                                                                                                                                                                                                                                                                                                                              |
| Secure orchestration storage (such as buckets)          | Scanner VMs operate in isolated private subnets without direct internet or Cortex Data Security access. They communicate exclusively through encrypted, cloud-native storage used for operational data and scan results, never raw customer data.                                                                                                                                                                                                                                                                                                                                                               |
| Temporary processing storage (such as artifact buckets) | For specific scans where direct data sharing is restricted, data is temporarily placed in encrypted regional storage for analysis. Cortex Data Security has no read permissions on this storage, and all data is deleted immediately after the job finishes.                                                                                                                                                                                                                                                                                                                                                    |
| Scanner isolation                                       | Each scanner VM is purpose-built with a strictly defined set of permissions and network access tailored to its specific job. This ensures complete compartmentalization between different scan types.                                                                                                                                                                                                                                                                                                                                                                                                           |
| Data encryption                                         | Security is enforced through universal encryption at rest and in transit. Advanced egress filtering locks down external traffic to verified destinations, and secrets are managed via your own cloud-native secret management service.                                                                                                                                                                                                                                                                                                                                                                          |
| Custom outposts                                         | A custom outpost lets you own parts of the outpost infrastructure that Cortex Data Security creates for a standard outpost, such as your own network, your own Azure app registration, how the outpost reaches the internet, or turn off outbound internet access, which makes some capabilities unavailable. Cortex Data Security creates the rest. When you plan, decide which parts you own, which teams manage them, and which permissions the deployment needs. You maintain the parts you own for the life of the outpost. For details, see [Working with custom outposts](working-with-custom-outposts). |

### Deployment criteria for choosing a standard outpost

A basic, standard outpost is suitable for your organization if the following conditions apply to your environment:

* Your organization is comfortable running a Cortex Data Security-generated template in your CSP account. For AWS, this is a CloudFormation or Terraform template. For other CSPs, this is a Terraform template.
* Default naming conventions, network topology, and resource configurations meet your governance requirements.
* You do not need to pre-create tenant-level identities, use your own VPC or VNet, or route egress through your own proxy.

{% hint style="info" %}
**Note**: Azure Entra ID app registration is supported, even for standard outposts.
{% endhint %}

If a standard outpost does not meet your requirements, you can create a custom outpost. For details, see [Working with custom outposts](working-with-custom-outposts).

## Outpost planning

Before creating outposts, we recommend you become familiar with how outposts work and then plan accordingly. For example, some points to consider include:

* A dedicated account is required for the outpost account. Make sure the dedicated account is free from other resources.
* Each cloud account (AWS account, Azure subscription, GCP project) can host only one outpost.
* An individual outpost instance is strictly bound to a single Cortex Data Security tenant and cannot be used to scan resources belonging to a different tenant or organization.
* Using an outpost requires additional cloud provider permissions and may incur additional cloud costs.
* Set up the required access and permissions for outpost scanning:
  * **Allow egress from your outpost to the Cortex-managed image-source accounts.** During scanning, the Cortex backend launches scanner VMs inside your outpost. These VMs boot from a Cortex-owned image that contains only Cortex scanner software; it never contains your data. Your outpost must be able to reach the Cortex accounts listed below (one or more per CSP) to pull this boot image and start the scanner VMs. If egress is blocked, for example, by a network policy, the scanner VMs cannot launch and scanning stops. Allow egress to:
    * AWS Commercial account: `686255949966`
    * AWS GovCloud account: `622687710055`
    * Azure subscription: `b69a91cb-d8fd-40cf-a396-219c0219b454`
    * Azure Gov Prod subscription: `79a60f94-884a-4118-93e1-51c21de34a85`
    * Azure gallery ID: `/CommunityGalleries/panoutposts-27aff7c6-2e68-49a3-b898-387b184b7614/Images`
    * Azure Gov gallery ID: `/subscriptions/79a60f94-884a-4118-93e1-51c21de34a85/resourceGroups/outpost-vm-disks/providers/Microsoft.Compute/galleries/Palo_Alto_Networks_Outposts`
    * GCP project: `xdr-shared-cicdvms-prod-eu-01` (`445665439087`)
  * **Establish the outpost's trust and access configuration with the Cortex platform.** Beyond the image egress described above, the outpost relies on a small, consistent set of access controls across all clouds: a federated-identity trust that lets the Cortex platform operate the outpost's scanner identities, a cloud-native secret store for any private-registry credentials, and your own perimeter and egress controls configured to permit the required paths. The specific identities, endpoints, and services differ by cloud provider.
  * **(Azure) Allow the outpost's static IP address in your Azure Functions access restrictions.** If your Azure Functions restrict inbound access by IP address, turn on **Static IP Access** when you onboard your Azure cloud instance, and add the IP address that Cortex Data Security retrieves to the allow list of your Azure Functions. Otherwise, the outpost cannot download the function code, and serverless scanning fails. For details, see [Configure advanced settings](../../microsoft-azure-cloud-onboarding/how-to-onboard-microsoft-azure#configure-advanced-settings-optional).

For exact implementation details, contact your Palo Alto Networks representative.

{% hint style="info" %}
**Notes:**

* Before you create your outpost, verify that your internet connection is active. An active internet connection is necessary for the notification to be sent to Cortex Data Security to create the new outpost.
* (Azure) Due to limitations in Terraform, the Azure subscription name cannot contain blanks. Take this into account while onboarding.
{% endhint %}

## What's next?

* [Create your outpost](outpost-creation-workflow)
* [View and manage outposts](view-and-manage-outposts)
