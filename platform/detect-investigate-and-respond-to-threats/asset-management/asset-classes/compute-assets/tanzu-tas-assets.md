# Tanzu TAS assets
> Review Tanzu Application Service (TAS) assets and their vulnerabilities in your environment.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
src: cortex-xsiam/detect-investigate-and-respond-to-threats/asset-management/asset-classes/compute-assets/tanzu-tas-assets, cortex-xdr/detect-investigate-and-respond-to-threats/asset-management/asset-classes/compute-assets/tanzu-tas-assets, cortex-cloud-posture-management/cloud-inventory-and-environment/asset-classes/compute-assets/tanzu-tas-assets, cortex-cloud-runtime-security/asset-managment/asset-classes/compute-assets/tanzu-tas-assets

VMware Tanzu Application Service (TAS) is a platform that lets developers deploy and run applications without managing the underlying servers, networking, or operating systems. Cortex extends asset inventory and vulnerability assessment to TAS environments, providing visibility across TAS compute, droplets, and running application instances. Use this information to discover TAS assets, prioritize vulnerabilities across your TAS environments, group findings by the TAS hierarchy, and route remediation to the teams that own each application.

TAS assets are discovered through the Cortex XDR agent installed on each Diego Cell.

### Prerequisites

| Prerequisite | Details |
|---|---|
| Cortex XDR agent | The Cortex XDR agent is deployed to your Diego Cells using the Tanzu Application Service Tile, with the relevant profile and policy applied. For more information, see [TAS Workloads](../../../../protect-your-endpoints/endpoint-security/endpoint-protection/caas-workloads-1.md). |
| License | Cortex Enterprise or Premium, Cortex, or Cortex |
| Required permissions | View or edit permissions for **Agent Prevention Policies** and **Asset Inventory**, aligned with standard Scope-Based Access Control (SBAC) for Cloud Workload Assets. |

### How TAS entities map to Cortex assets

TAS uses its own names for the components it manages. Cortex maps each TAS entity to an asset type, and adds a new asset type for TAS applications, listed under **Tanzu TAS Apps**.

| TAS entity | Description | Cortex asset |
|---|---|---|
| Application | An application deployed to TAS. | Tanzu TAS Apps (new asset type) |
| Application instance | A running copy of an application on a Diego Cell. | Container instance |
| Droplet | The packaged application artifact that runs on a Diego Cell. | Container image |
| Diego Cell | The Linux VM that hosts running application instances. | VM instance |
| Blobstore | The TAS storage that holds droplets and other artifacts. | Not inventoried. See Limitations. |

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

Cortex scans the following TAS assets for vulnerabilities:

* **Droplets** that are running on a Diego Cell
* **Diego Cells** as the host VMs that run the applications

Findings are automatically associated with the related TAS applications. Review these findings in the vulnerabilities dashboard and findings view. Vulnerabilities are not shown on the TAS application's asset card.

### Search TAS assets with graph queries

Because TAS assets are connected through asset relationships, you can use graph search to run queries across the TAS hierarchy. For example, find critical vulnerabilities on TAS container instances.

### Navigate from runtime issues to TAS assets

Cortex also protects Diego Cells at runtime. When the agent detects malicious activity on a Diego Cell, the issue includes TAS evidence. In the issue's **Affected Assets** section, select a TAS asset to open its asset card. For information on runtime protection for TAS, see [TAS Workloads](../../../../protect-your-endpoints/endpoint-security/endpoint-protection/caas-workloads-1.md).

### Limitations

* **Blobstore scanning:** Cortex scans only droplets that are running on a Diego Cell. Droplets stored in the Blobstore that are not running are not inventoried or scanned.
* **TAS compliance:** Compliance checks specific to TAS components are not available.
