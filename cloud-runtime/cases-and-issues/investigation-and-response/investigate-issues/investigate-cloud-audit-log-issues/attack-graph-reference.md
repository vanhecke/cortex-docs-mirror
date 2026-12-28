---
description: >-
  Reference for node types, insights, IP popover fields, and edge labels in
  cloud audit log attack graphs.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Attack graph reference

Node types, insights, IP popover fields, and edge labels in the attack graph of a cloud audit log issue.

### Node types

The attack graph uses the following node types.

| Node type       | Represents                                                                  | Hover details                                           |
| --------------- | --------------------------------------------------------------------------- | ------------------------------------------------------- |
| **IP**          | A source IP address in the issue events                                     | IP popover with network details and threat intelligence |
| **Identity**    | A user, service account, or role that performed cloud operations            | Asset details, insights, and **View details**           |
| **Cloud asset** | A resource the identity acted on                                            | Asset details, insights, and **View details**           |
| **Group**       | More than four sibling nodes with the same connections, class, and category | Expand the group node to show the member nodes          |

**View details** appears only when Cortex Cloud has an inventory record for the asset. Group nodes are collapsed by default.

### Asset and identity insights

Insights add posture and risk context to the attack graph. An identity or cloud asset node shows an insight when the asset inventory reports the matching condition. The attack graph can show the following insights:

* **Internet exposed**
* **Excessive permissions**
* **Sensitive data**
* **Inactive**
* **Admin permissions**
* **MFA disabled**
* **Guest**

### IP popover fields

The IP popover shows the following fields. A field is hidden when no value is available.

| Field                           | Description                                     |
| ------------------------------- | ----------------------------------------------- |
| **Version**                     | IP version                                      |
| **Geolocation**                 | Country of the IP address                       |
| **ASN & ISP**                   | Autonomous system number and network operator   |
| **Scope**                       | Network scope of the IP address                 |
| **Services**                    | Services associated with the IP address         |
| **Anonymous**                   | Whether the IP address is anonymized: Yes or No |
| **Infrastructure Type**         | Type of infrastructure behind the IP address    |
| **Threat intelligence verdict** | Reputation verdict for the IP address           |
| **Threat actor attribution**    | Threat actors associated with the IP address    |

### Edge labels

An edge label shows one of the following.

| Edge label               | Meaning                                                                                                   |
| ------------------------ | --------------------------------------------------------------------------------------------------------- |
| **Used by**              | Links a source IP address to the identity that used the IP address. The edge carries no operations.       |
| **Operation name**       | The identity performed one distinct operation on the target. The operation can have more than one status. |
| _**N**_**&#x20;actions** | The identity performed two or more distinct operations on the target.                                     |

Select an edge label to open the **Actions** popover, which lists each operation with the total count and a count for each status. An edge to a group node combines the operations of every member node.
