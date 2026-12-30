# Cloud causality view

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Investigate issues > Causality view > Cloud causality view
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-issues/causality-view/cloud-causality-view
Products: cortex-cloud-runtime, cortex-cloud
Summary: Investigate causal relationships for cloud security issues.
On the cloud causality view you can analyze and respond to Cortex Cloud issues and cloud audit logs. On this view you can see the causality (cause and effect) of events of the entire process execution chain that led up to the issue. The cloud causality view presents the event identity and /or IP address and the actions performed by the identity on the cloud resource. On each node in the CI chain, Cortex Cloud provides information to help you understand what happened around the event.

> **Note:** **Note:** For issues raised from cloud audit logs (AWS, Google Cloud, and Azure), the issue card also includes an evidence section with an attack graph, outstanding indicators, an attack timeline, and suggested XQL queries. For details, see Investigate cloud detection issues.

The following sections describe the different areas of the cloud causality view:

**Causality instance chain**

Includes the graphical representation of the Causality Instance (CI) along with other information and capabilities to enable you to conduct your analysis.

The view presents a single event CI chain. The CI chain is built from Identity and Resource nodes. The Identity node represents for example keys, service accounts, and users, while the Resource node represents for example network interfaces, storage buckets, or disks. When available, the chain might also include an IP address and issue that were triggered on the Identity and Cloud Resource.

Causality data is displayed as follows:

* **Identity node:** Displays the name of the identity, generated issue information, and if available the associated IP address.
* **IP address node:** Displays the IP address associated with the Identity.
* **Operations:** Lists the type of operations performed by the identity on the cloud resources. Hover over the operation to display the original operation name as provided by the cloud Provider.
* **Cloud resource node:** Displays the referenced resource on which the operation was performed. For more information about the cloud resources icons, see [Causality icons key](causality-icons-key.md).

#### **Navigation**

You can move the chain, extend it, and modify it. To adjust the appearance of the CI chain, use the size controls on the right. You can also move the chain by selecting and dragging it. To return the chain to its original position and size, click [image: causality-view-reset-icon.png] in the lower-right of the CI graph.

#### To further investigate the user

1. Hover over an Identity node to display, if available, the identity Analytics Profiles.
2. Select the Identity node to display in the Entity Data section additional information about the Identity entity.
3. Select the issue icon to display additional information in the Forensic Highlights section.

#### To further investigate the resource

1. Hover over a resource node to display, if available, the resource Analytics Profiles and Resource Editors statistics.
2. Select the resource node to display in the Entity Data section additional information about the resource entity.

**Information Overview**

Summarizes information about the issue you are analyzing, including the type of Cloud Provider, Project, and Region on which the event occurred. Select **View Raw Log** to view the raw log as provided by the Cloud Provider in JSON format.

**All Events table**

Displays up to 100,000 related events and up to 1,000 related issues. In the **All Events** table, Cortex Cloud displays detailed information about each of the related events. To simplify your investigation, Cortex Cloud scans your Cortex Cloud data aggregating the events that have the same Identity or Resource and displays the entry with an [image: cloud-causality-aggregated-events.png] aggregated icon. Right-click and select **Show Grouped Events** to view the aggregated entries.

Entries highlighted in red indicate that the specific event created an issue. To continue the investigation, right-click to **View in XQL**. To continue the investigation, in the **Issues** table, right-click an issue to see the available actions.

**Key of cloud resource icons**

The following table lists the cloud resource icons:

| Icon | Type of Resource |
| --- | --- |
| [image: cloud-causality-compute-instance.png] | Compute instance resource |
| [image: cloud-causality-disks.png] | Disk resource |
| [image: cloud-causality-general.png] | General resource |
| [image: cloud-causality-images.png] | Image resource |
| [image: cloud-causality-network-interface.png] | Network interface resource |
| [image: cloud-causality-fw.png] | Security group (FW rule) resource |
| [image: cloud-causality-bucket.png] | Storage bucket resource |
| [image: cloud-causality-vpc.png] | Virtual private cloud (VPC) resource |
