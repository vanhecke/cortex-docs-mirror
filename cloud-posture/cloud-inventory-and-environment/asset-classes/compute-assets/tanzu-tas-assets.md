---
description: >-
  Review Tanzu Application Service (TAS) assets and their vulnerabilities in
  your environment.
tags:
  - cortex-cloud
  - cortex-cloud-posture
---

# Tanzu TAS assets

VMware Tanzu Application Service (TAS) is a platform that lets developers deploy and run applications without managing the underlying servers, networking, or operating systems. Cortex Cloud extends asset inventory and vulnerability assessment to TAS environments, providing visibility across TAS compute, droplets, and running application instances. Use this information to discover TAS assets, prioritize vulnerabilities across your TAS environments, group findings by the TAS hierarchy, and route remediation to the teams that own each application.

TAS assets are discovered through the Cortex XDR agent installed on each Diego Cell.

### Prerequisites

<table><thead><tr><th width="250">Prerequisite</th><th>Details</th></tr></thead><tbody><tr><td>Cortex XDR agent</td><td>The Cortex XDR agent is deployed to your Diego Cells using the Tanzu Application Service Tile, with the relevant profile and policy applied. For more information, see <a href="https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/endpoint-security/endpoint-protection/caas-workloads-1">TAS Workloads</a>.</td></tr><tr><td>License</td><td>Cortex XSIAM Enterprise or Premium, Cortex Cloud, or Cortex XDR</td></tr><tr><td>Required permissions</td><td>View or edit permissions for <strong>Agent Prevention Policies</strong> and <strong>Asset Inventory</strong>, aligned with standard Scope-Based Access Control (SBAC) for Cloud Workload Assets.</td></tr></tbody></table>

### How TAS entities map to Cortex Cloud assets

TAS uses its own names for the components it manages. Cortex Cloud maps each TAS entity to an asset type, and adds a new asset type for TAS applications, listed under **Tanzu TAS Apps**.

<table><thead><tr><th width="180">TAS entity</th><th>Description</th><th width="200">Cortex Cloud asset</th></tr></thead><tbody><tr><td>Application</td><td>An application deployed to TAS.</td><td>Tanzu TAS Apps (new asset type)</td></tr><tr><td>Application instance</td><td>A running copy of an application on a Diego Cell.</td><td>Container instance</td></tr><tr><td>Droplet</td><td>The packaged application artifact that runs on a Diego Cell.</td><td>Container image</td></tr><tr><td>Diego Cell</td><td>The Linux VM that hosts running application instances.</td><td>VM instance</td></tr><tr><td>Blobstore</td><td>The TAS storage that holds droplets and other artifacts.</td><td>Not inventoried. See <a href="#limitations">Limitations</a>.</td></tr></tbody></table>

TAS assets are linked to each other. For example, you can navigate from an application instance to the Diego Cell that hosts it, or to the droplet it runs.

### View TAS assets

To view TAS applications, navigate to **Inventory** → **All Assets** → **Compute** → **Tanzu TAS Apps**.

The dashboard summarizes your TAS applications, and the inventory table lists each application with the following TAS-specific columns, in addition to standard asset columns such as **Name**, **Realm**, **Type**, **Cloud Region**, and **Cloud Zone**:

* **TAS Foundation**: The TAS installation the application runs in.
* **TAS Org**: The organization the application belongs to, typically a business unit or team.
* **TAS Space**: The space the application runs in, typically an environment such as development or production.

Use these columns to filter applications and associate findings with the divisions and teams that own them. Select an application to open its asset card.

**Diego Cells**

Diego Cells appear in the inventory under **VM Instances**. Each Diego Cell is enriched with TAS platform metadata, including:

* TAS deployment name, UUID, and version
* Foundation GUID
* System domain
* IaaS provider

### Vulnerability scanning

Cortex Cloud scans the following TAS assets for vulnerabilities:

* **Droplets** that are running on a Diego Cell
* **Diego Cells** as the host VMs that run the applications

Findings are automatically associated with the related TAS applications. Review these findings in the vulnerabilities dashboard and findings view. Vulnerabilities are not shown on the TAS application's asset card.

### Search TAS assets with graph queries

Because TAS assets are connected through asset relationships, you can use graph search to run queries across the TAS hierarchy. For example, find critical vulnerabilities on TAS container instances.

### Navigate from runtime issues to TAS assets

Cortex Cloud also protects Diego Cells at runtime. When the agent detects malicious activity on a Diego Cell, the issue includes TAS evidence. In the issue's **Affected Assets** section, select a TAS asset to open its asset card. For information on runtime protection for TAS, see [TAS Workloads](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/endpoint-security/endpoint-protection/caas-workloads-1).

### Limitations

* **Blobstore scanning:** Cortex Cloud scans only droplets that are running on a Diego Cell. Droplets stored in the Blobstore that are not running are not inventoried or scanned.
* **TAS compliance:** Compliance checks specific to TAS components are not available.
