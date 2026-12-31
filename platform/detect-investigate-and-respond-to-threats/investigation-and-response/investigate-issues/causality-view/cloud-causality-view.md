# Cloud causality view
> Investigate cloud identities and resources in Cortex with the cloud causality view.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/causality-view/cloud-causality-view, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/investigate-issues/causality-view/cloud-causality-view, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-issues/causality-view/cloud-causality-view

On the cloud causality view you can analyze and respond to Cortex issues and cloud audit logs. On this view you can see the causality (cause and effect) of events of the entire process execution chain that led up to the issue. The cloud causality view presents the event identity and /or IP address and the actions performed by the identity on the cloud resource. On each node in the CI chain, Cortex provides information to help you understand what happened around the event.

[only CLOUD-RT]

**Note:**
**Note:** For issues raised from cloud audit logs (AWS, Google Cloud, and Azure), the issue card also includes an evidence section with an attack graph, outstanding indicators, an attack timeline, and suggested XQL queries. For details, see Investigate cloud detection issues.

[/only]

The following sections describe the different areas of the cloud causality view:

**Causality instance chain**

Includes the graphical representation of the Causality Instance (CI) along with other information and capabilities to enable you to conduct your analysis.

The view presents a single event CI chain. The CI chain is built from Identity and Resource nodes. The Identity node represents for example keys, service accounts, and users, while the Resource node represents for example network interfaces, storage buckets, or disks. When available, the chain might also include an IP address and issue that were triggered on the Identity and Cloud Resource.

Causality data is displayed as follows:

[only XSIAM]

* **Identity node:** Displays the name of the identity, generated issue information, and if available the associated IP address.
* **IP address node:** Displays the IP address associated with the Identity.
* **Operations:** Lists the type of operations performed by the identity on the cloud resources. Hover over the operation to display the original operation name as provided by the cloud Provider.
* **Cloud resource node:** Displays the referenced resource on which the operation was performed. For more information about cloud resource icons, see **Key of cloud resource icons** below.

[/only]

[only XDR]

* **Identity node:** Displays the name of the identity, generated issue information, and if available the associated IP address.
* **IP address node:** Displays the IP address associated with the Identity.
* **Operations:** Lists the type of operations performed by the identity on the cloud resources. Hover over the operation to display the original operation name as provided by the cloud Provider.
* **Cloud resource node:** Displays the referenced resource on which the operation was performed. For more information about the cloud resources icons, see Key of cloud resource icons.

[/only]

[only CLOUD-RT]

* **Identity node:** Displays the name of the identity, generated issue information, and if available the associated IP address.
* **IP address node:** Displays the IP address associated with the Identity.
* **Operations:** Lists the type of operations performed by the identity on the cloud resources. Hover over the operation to display the original operation name as provided by the cloud Provider.
* **Cloud resource node:** Displays the referenced resource on which the operation was performed. For more information about the cloud resources icons, see [Causality icons key](causality-icons-key.md).

[/only]

#### **Navigation**

You can move the chain, extend it, and modify it. To adjust the appearance of the CI chain, use the size controls on the right. You can also move the chain by selecting and dragging it. To return the chain to its original position and size, click [icon: causality view reset icon] in the lower-right of the CI graph.

[only XSIAM CLOUD-RT]

#### To further investigate the user

1. Hover over an Identity node to display, if available, the identity Analytics Profiles.
2. Select the Identity node to display in the Entity Data section additional information about the Identity entity.
3. Select the issue icon to display additional information in the Forensic Highlights section.

#### To further investigate the resource

1. Hover over a resource node to display, if available, the resource Analytics Profiles and Resource Editors statistics.
2. Select the resource node to display in the Entity Data section additional information about the resource entity.

[/only]

**Information Overview**

Summarizes information about the issue you are analyzing, including the type of Cloud Provider, Project, and Region on which the event occurred. Select **View Raw Log** to view the raw log as provided by the Cloud Provider in JSON format.

**All Events table**

Displays up to 100,000 related events and up to 1,000 related issues. In the **All Events** table, Cortex displays detailed information about each of the related events. To simplify your investigation, Cortex scans your Cortex data aggregating the events that have the same Identity or Resource and displays the entry with an  aggregated icon. Right-click and select **Show Grouped Events** to view the aggregated entries.

Entries highlighted in red indicate that the specific event created an issue. To continue the investigation, right-click to **View in XQL**. To continue the investigation, in the **Issues** table, right-click an issue to see the available actions.

**Key of cloud resource icons**

The following table lists the cloud resource icons:

| Icon | Type of Resource |
|---|---|
| | Compute instance resource |
| [icon: cloud causality disks] | Disk resource |
| [icon: cloud causality general] | General resource |
| [icon: cloud causality images] | Image resource |
| | Network interface resource |
| [icon: cloud causality fw] | Security group (FW rule) resource |
| [icon: cloud causality bucket] | Storage bucket resource |
| [icon: cloud causality vpc] | Virtual private cloud (VPC) resource |
