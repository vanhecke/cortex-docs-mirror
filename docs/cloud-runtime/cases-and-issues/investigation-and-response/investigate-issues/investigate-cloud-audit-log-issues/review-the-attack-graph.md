# Review the attack graph

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Investigate issues > Investigate cloud audit log issues > Review the attack graph
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-issues/investigate-cloud-audit-log-issues/review-the-attack-graph
Products: cortex-cloud-runtime, cortex-cloud
Summary: Use the attack graph to investigate cloud audit log issues and assess affected assets.
Confirm whether the identity, source IP address, and cloud operations in a cloud audit log issue fit together, and see how exposed or privileged the affected assets are.

The attack graph is the first of the four parts in the issue card **Evidence** section. Start with the attack graph to judge whether the activity is plausible. The attack graph reads left to right: source IP addresses, then identities, then the cloud assets the identities acted on.

**Prerequisites:**

* The issue is a cloud audit log issue. For eligibility, see [Investigate cloud audit log issues]().
* The cloud accounts involved are onboarded to Cortex Cloud. An asset links to the asset inventory only when Cortex Cloud has an inventory record for the asset.

### Read the attack graph

1. Open the issue, and then go to the **Evidence** section.
2. Follow the attack graph from left to right, and read each edge label:
   * An edge from an IP address to an identity reads **Used by**.
   * An edge with one distinct operation shows the operation name.
   * An edge with two or more distinct operations shows the count, such as **3 actions**.
3. To see every operation on an edge, select the edge label. The **Actions** popover lists each operation with the total count and a count for each status. To dismiss the **Actions** popover, select **Close**.
4. Review the insights on identity and cloud asset nodes, such as **Internet exposed**, **Sensitive data**, or **Admin permissions**. Treat the issue as higher priority when the actor has access to exposed, sensitive, or highly privileged assets.
5. To review an identity or cloud asset, hover over the node. To open the asset inventory record, select **View details**.
6. To review a source IP address, hover over the IP node. The IP popover shows network details and threat intelligence.
7. To find a node, zoom, or re-center, use the attack graph toolbar.

When more than four sibling nodes share the same connections, class, and category, the attack graph collapses the sibling nodes into one group node. Group nodes are collapsed by default. Expand a group node to see the member nodes. An edge to a group node combines the operations of every member node.

When the issue has no graph data, the attack graph shows "No causality graph available."

### Show related cases

1. On the attack graph toolbar, open the layers menu.
2. Select **Related Cases**.

Assets that take part in other cases show a case badge. Use the case badges to find out whether the same identity or resource is part of a wider attack.

When no asset in the attack graph has cases, **Related Cases** is unavailable.
