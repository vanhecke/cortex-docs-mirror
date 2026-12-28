---
tags:
  - cortex-cloud
---

# Outpost planning

Consider the following before starting to create your outpost.

### **Choose scan mode**

Decide whether to employ a Cortex-managed cloud scan or an outpost scan. The key difference between the cloud scan and the outpost scan lies in the ownership and management of the scanning infrastructure.

Whichever type of scan you choose, behind the scenes, the scans employ virtually identical implementations with the same functionality and similar infrastructure.

Here are some considerations to help you choose which scan to use.

<table data-header-hidden><thead><tr><th valign="top"></th><th valign="top"></th></tr></thead><tbody><tr><td valign="top"><strong>Cloud scan (</strong><em><strong>Recommended</strong></em><strong>)</strong></td><td valign="top"><strong>Outpost scan</strong></td></tr><tr><td valign="top">Configure a managed outpost when there is sufficient trust between you and Cortex Cloud. In this case, Cortex accesses your environment more extensively and with less mediation. For DSPM, a cloud scan means that your actual data is accessible to Palo Alto Networks—not just metadata. Customer data is deleted after scanners have completed. Their data is not kept and zero trust security is used to secure their data in Palo Alto Networks-owned accounts. Cortex-managed outposts require zero management from you. Most of the cloud resources involved are charged to Palo Alto Networks instead of to you, so scan costs are reduced. DSPM on SaaS (such as for Snowflake and Office 365) is currently supported only for cloud scan.</td><td valign="top">If you operate in a highly regulated market with a healthy “mistrust” of vendors, or for compliance with certain regulations for which we are not compliant “out of the box,” you might prefer to prevent access to your data from outside your network boundary. In this case, you can choose to deploy and manage your own outpost. For DSPM, only metadata is accessible to Palo Alto Networks—not your actual data. This mode requires additional cloud provider permissions and may incur additional cloud costs. For compliance with certain regulations, you might prefer keeping your data within your own boundaries. Because the outpost scan is customer-managed, the scan incurs some additional maintenance overhead. This includes securing the outpost, managing the necessary IAM roles and permissions, and adjusting cloud provider quotas to meet workload demands. Actively manage your capacity and quotas to meet the workload requirements.</td></tr></tbody></table>

Keep in mind that an “idle” outpost, with no scanning activity, incurs almost no baseline billings for Cloud Infrastructure Resources, regardless of the type of outpost.

### **Plan workload requirements based on quotas**

Configure the outpost to meet workload requirements. Palo Alto Networks requires that you configure a mandatory dedicated account for the outpost, because the quotas are calculated based on a combination of Palo Alto Networks requirements and your workload requirements.

Here are some limits and quotas to consider while planning your outpost:

* **Dynamic resource sizing:** Scanner VM families, types, and sizes are dynamically selected based on the immediate scanning workload and continuous analysis of current cloud resources, prioritizing temporary capacity (like spot instances) for financial savings.
* **Dynamic scaling and failover:** Scanner VMs are designed to automatically scale out by switching capacity types if needed. If a spot instance cannot be scheduled or is interrupted (overhead/crash), the system immediately provisions an on-demand instance to complete the scanning workload without interruption.
* **Capacity preference:** This spot/on-demand selection logic is consistent across all scanning domains (ADS, Registry, Serverless). However, DSPM jobs, due to their long-running nature, are typically configured to utilize on-demand instances by default for improved stability.

{% hint style="info" %}
**Tip for AWS**:\
AWS supports [automatic quota management](https://aws.amazon.com/about-aws/whats-new/2025/11/automatic-quota-management-service-quota-management/).
{% endhint %}

### **Be aware of outpost operational states and cost implications**

The operational status of a customer-managed outpost directly determines the incurred cloud costs. Costs are strictly tied to active scanning workloads.

<table data-header-hidden><thead><tr><th valign="top"></th><th valign="top"></th><th valign="top"></th></tr></thead><tbody><tr><td valign="top"><strong>State</strong></td><td valign="top"><strong>Description</strong></td><td valign="top"><strong>Cost implications</strong></td></tr><tr><td valign="top">Idle state</td><td valign="top">The outpost is deployed but there is no active scanning workload. Resources like the communication buckets are provisioned but static.</td><td valign="top">An "idle" outpost, with no scanning activity, incurs almost no baseline billings for cloud infrastructure resources.</td></tr><tr><td valign="top">Active scanning state</td><td valign="top">Scanning jobs are running for ADS, Registry, or DSPM. Ephemeral VMs are actively spun up to perform security analysis on customer data.</td><td valign="top">Workload costs are calculated based on the consumption of dynamic resources, including VM execution time, storage IOPS, and API calls. The system attempts to use spot instances where available to reduce these costs.</td></tr><tr><td valign="top">Audit/cleanup state</td><td valign="top">Active scanning is complete, but the communication bucket still contains scan outputs (metadata, findings) for auditing purposes. The scan outputs remain for approximately 7 days, as this is the bucket’s configured retention policy. During this state, all dynamic resources (VMs, attached volumes) have been terminated.</td><td valign="top">A minimal storage cost is incurred for the low-volume storage of metadata in the communication bucket, which is retained for an auditing period of approximately 7 days, expiring according to the bucket’s configured retention policy.</td></tr></tbody></table>

### **Determine level of customization**

After choosing outpost scan mode, decide whether to deploy a standard outpost or to use one of the customization options described under [Outpost customization](../outpost-scan-concepts#outpost-customization). This decision is permanent for the life of the outpost, and it changes both the permissions the deployment requires and the responsibilities you retain afterward.

The following table compares the options. Weigh them against your organization's governance requirements and the operational capacity of the teams who will own the outpost after deployment.

<table data-header-hidden data-search="false"><thead><tr><th valign="top"></th><th valign="top"></th><th valign="top"></th><th valign="top"></th></tr></thead><tbody><tr><td valign="top"></td><td valign="top"><strong>Standard outpost</strong></td><td valign="top"><strong>BYOA (Azure only)</strong></td><td valign="top"><strong>BYON (AWS, Azure, GCP)</strong></td></tr><tr><td valign="top"><strong>What you provide</strong></td><td valign="top">Nothing. The deployment creates all resources.</td><td valign="top">The Entra ID app registration and its service principal.</td><td valign="top">The virtual networks, subnets, and network security rules.</td></tr><tr><td valign="top"><strong>Permissions required at deployment</strong></td><td valign="top">Broadest. On Azure, includes tenant-scoped Application.ReadWrite.All to create the app registration.</td><td valign="top">Narrower. The Terraform runner holds object-scoped ownership of one app registration and no tenant-wide permission.</td><td valign="top">Narrower on network resource creation. The deployment does not create network infrastructure.</td></tr><tr><td valign="top"><strong>Directory / tenant-level writes by Cortex Cloud</strong></td><td valign="top">The deployment creates the app registration in your directory.</td><td valign="top">None beyond the single app registration you supply.</td><td valign="top">Unchanged from standard, unless combined with BYOA.</td></tr><tr><td valign="top"><strong>Network control</strong></td><td valign="top">Cortex Cloud defines and manages the network, including CIDR ranges and security rules.</td><td valign="top">Cortex Cloud defines and manages the network.</td><td valign="top">You define and manage the network, and can apply your own egress inspection, logging, and private connectivity policies.</td></tr><tr><td valign="top"><strong>Setup effort</strong></td><td valign="top">Lowest. Run the wizard and apply the Terraform.</td><td valign="top">Moderate. One app registration to create in advance, using a provided script or the Azure portal.</td><td valign="top">Highest. Requires network design, CIDR allocation, and coordination with your network team before deployment.</td></tr><tr><td valign="top"><strong>Ongoing responsibility</strong></td><td valign="top">Cortex Cloud manages all outpost infrastructure.</td><td valign="top">You own the lifecycle of the app registration, including any credential rotation policy applied to it.</td><td valign="top">You own the network for the outpost's lifetime, including adding capacity when outpost regions are added and keeping scanner reachability intact.</td></tr><tr><td valign="top"><strong>Troubleshooting</strong></td><td valign="top">Palo Alto Networks diagnoses infrastructure issues directly.</td><td valign="top">Largely unchanged. App registration misconfiguration is a distinct failure mode you resolve.</td><td valign="top">Network faults require joint diagnosis between your network team and Palo Alto Networks, which lengthens resolution time.</td></tr><tr><td valign="top"><strong>Time to deploy</strong></td><td valign="top">Shortest.</td><td valign="top">Slightly longer than standard.</td><td valign="top">Longest. Plan for a network design cycle before deployment.</td></tr><tr><td valign="top"><strong>Best suited to</strong></td><td valign="top">Most organizations. Recommended unless a specific governance constraint applies.</td><td valign="top">Organizations with strict governance over Entra ID tenant-level resources.</td><td valign="top">Organizations with a centrally governed network architecture or audit requirements covering scanning traffic paths.</td></tr><tr><td valign="top"><strong>Availability</strong></td><td valign="top">Generally available.</td><td valign="top">Generally available.</td><td valign="top">Generally available as of the Cortex Cloud 2.3 release.</td></tr></tbody></table>

{% hint style="info" %}
**Note**:\
BYON (Bring Your Own Network) is a feature that is generally available as of the Cortex Cloud 2.3 release.
{% endhint %}

### **Review outpost resources and permissions**

Familiarize yourself with the expected outpost anatomy—meaning the components, resources, roles (and their permissions) that will be added to the outpost during the creation process.

* The Palo Alto Networks deployment model deploys the entire infrastructure in a single container, such as a resource group (Azure), project (GCP), or regional structure (AWS). All required resources are then deployed in different locations. We don't support a deployment model that spreads the outpost across multiple containers (one per location). Plan accordingly.
* Palo Alto Networks requires that you create a mandatory dedicated account (AWS), subscription (Azure), or project (GCP) for outpost deployment.

{% hint style="info" %}
**Note**:\
When the provided Outpost Infrastructure as Code (IaC) templates are analyzed, the analysis may report numerous misconfiguration issues. This typically occurs because the outpost's architecture, which is secure by design, creates numerous granular resources (roles, policies, rules) that are often duplicated across internal modules, artificially amplifying the total issue count.\
Most findings are classified as low severity and are necessary to support the secure operational requirements of the outpost. Analyze high-severity findings, but the majority of low-severity findings can be accepted.
{% endhint %}
