---
description: >-
  Request an Inventory or Nodes and containers scan for an eligible Kubernetes
  cluster.
tags:
  - cortex-cloud
  - kspm
---

# Run an on-demand Kubernetes cluster scan

## Overview <a href="#run-an-on-demand-kubernetes-cluster-scan" id="run-an-on-demand-kubernetes-cluster-scan"></a>

The Kubernetes Connector scans each cluster on a schedule. An on-demand scan gets current results for one cluster without waiting for the next scheduled scan. For example, run one after you deploy new workloads or fix a finding. On-demand scans add to the schedule and don't replace it. You request each scan for one cluster at a time. Bulk requests across several clusters aren't supported.

### Scan types <a href="#scan-types" id="scan-types"></a>

The **Request scan** dialog has two scan types. You can select one or both.

| Scan type                   | What it scans                                                                                           | Cooldown  | Selected by default | Use when                                                                                                  |
| --------------------------- | ------------------------------------------------------------------------------------------------------- | --------- | ------------------- | --------------------------------------------------------------------------------------------------------- |
| **Inventory scan**          | Collects the full inventory of Kubernetes resources in the cluster.                                     | One hour  | ✓                   | You added, changed, or removed Kubernetes resources and want the inventory and posture findings to match. |
| **Nodes & containers scan** | Scans every node in the cluster, including container images, for vulnerabilities and misconfigurations. | Six hours | ✗                   | You patched nodes or rebuilt images and want to confirm the fix.                                          |

After you request a scan type, you can't request that type again until its cooldown ends. During the cooldown, the checkbox for that scan type is unavailable, and a countdown badge shows when you can request it again. You can't change cooldown periods.

{% hint style="warning" %}
**Important**: The **Nodes & containers scan** uses a lot of CPU and memory on the cluster. The six-hour cooldown protects cluster performance, so schedule the scan for a time when the extra load is acceptable.
{% endhint %}

### Before you start <a href="#before-you-start" id="before-you-start"></a>

* **The cluster has a Kubernetes Connector.** If it doesn't, the cluster menu shows **Deploy connector** instead of **Request scan**.
* **The connector is version 2.0 or later.** On earlier versions, the option appears as **Request scan (Update required)** and is unavailable. Upgrade the connector to turn it on.
* **The connector is connected.** The connector must have sent a heartbeat to Cortex Cloud in the last 15 minutes. If it hasn't, the dialog shows **Action temporarily unavailable. The connector connectivity cannot currently be verified.** The connector normally sends a heartbeat every 30 seconds, so this message usually means the connector isn't running or can't reach Cortex Cloud.

Any user who can open the Kubernetes Clusters inventory can request a scan. No additional role is required.

### Request a scan <a href="#request-a-scan" id="request-a-scan"></a>

1. Go to **Kubernetes Asset Inventory** > **Kubernetes Clusters**.
2. Right-click the cluster row, and then select **Request scan**. You can also open the cluster details panel and select **Request scan** from the actions menu.
3. In the **Request scan** dialog, check the cluster details to make sure you selected the right cluster. The details are the cluster name, distribution, cloud account, and cloud provider.
4. Under **Select scan type**, select **Inventory scan**, **Nodes & containers scan**, or both.
5. Select **Request**.

### Results <a href="#results" id="results"></a>

Cortex Cloud shows **Scan Requested** and a message for each scan type you requested:

* **An Inventory scan was successfully requested**
* **A Nodes and Containers scan was successfully requested**

The scan doesn't start right away. It starts the next time the connector sends a heartbeat, normally within about 30 seconds. Results appear in the inventory and findings when the scan finishes.
