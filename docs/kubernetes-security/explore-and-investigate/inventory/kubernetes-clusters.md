# Kubernetes clusters

Path: Kubernetes Security > Explore and investigate > Inventory > Kubernetes clusters
Source: https://cortex-docs.paloaltonetworks.com/kubernetes-security/explore-and-investigate/inventory/kubernetes-clusters
Products: cortex-cloud, kspm
Summary: View Kubernetes cluster inventory, status, scan methods, protection coverage, and detailed asset information.
### Overview

The Kubernetes Clusters page provides a macro view of the entire cluster environment discovered by Cortex Cloud. The inventory view shows details for each cluster, including the cluster name, Kubernetes platform, Kubernetes version, cloud account, the scan method used to collect data (Agentless or Connector), and its connectivity status. You can access the Kubernetes Clusters page by navigating to **Modules > Kubernetes Security > Kubernetes Assets Inventory or from Inventory > Assets > All Assets > Compute**.

### Dashboard widgets

The Kubernetes Clusters page provides a high-level overview of the containerized infrastructure through four primary data widgets:

* **Kubernetes clusters distribution**: Displays the total count of managed clusters segmented by their respective hosting platforms (e.g., EKS, GKE, OpenShift, AKS).
* **Kubernetes version distribution**: Provides a breakdown of the specific Kubernetes software versions currently running across the active environment.
* **Protection Coverage**: Offers a security status view that highlights the proportion of clusters where the security connector is either deployed or remains undeployed, indicating overall security visibility.
* **Scan method distribution**: Shows how clusters are distributed across collection methods (Agentless, Connector, or not collected). This widget is available from the widget dropdown above the clusters table and is not displayed by default.

### Clusters table

The Kubernetes Clusters table serves as the central location for granular cluster management. It offers a comprehensive, detailed view of each cluster, enabling administrators to assess the specific status and metadata of individual assets within the environment.

### Connectivity management

You can access the Kubernetes Connectivity Management page from the Kubernetes Clusters page to view cluster connectors and all related information.

### Key capabilities

* **Asset visibility**: Provides a centralized list of all clusters, including hosting platforms, versions, account identifiers, and custom tagging for easy categorization.
* **Operational status**: Allows you to track Last Seen and Last Scan timestamps to ensure real-time visibility and audit readiness across the environment.
* **Scan method and connectivity**: Each cluster shows the method used to collect its data, Agentless or Connector, and its connectivity status (Healthy, Error, or Warning). When a cluster is not Healthy, open the cluster's side panel to view the connectivity status reason.

> **Note:** **Note**: Private EKS and AKS clusters covered by agentless disk scanning show inventory rebuilt from worker-node disks, refreshed at most once every 24 hours. For details, see [Agentless coverage for private clusters](../../onboard-and-configure/agentless-kubernetes-security/agentless-coverage-for-private-clusters.md).

* **Real-time coverage**: For each cluster, shows how many nodes have a successfully deployed real-time protection agent, how many agents have deployment errors, and how many nodes have no agent. For details, see **Find clusters where real-time protection is incomplete**.
* **Connectivity and remediation**: Displays the current deployment state of security connectors. Click the Deploy button at the top of the page to launch the Kubernetes Connector and manage the deployment of security connectors for your clusters.
* **Customization and filtering**: Supports flexible data manipulation through filter controls and configurable display settings to tailor the view based on specific investigation or reporting needs.

### Data availability

Data for the **Resource Explorer**, **Risks**, and **Vulnerabilities** tabs appears after the posture management solution is deployed.

### Cluster details

Selecting a cluster in the table opens its detailed asset card. The tabs displayed depend on the cluster's connection status and may include:

* **Overview**: Summarizes the high-level identifying details and security posture of the cluster. Cluster details, including asset ID, provider, cloud region, and asset groups. The Overview tab also shows the cluster's scan method and connectivity status, and it displays connector details for Connector-managed clusters. A clickable relationship graph allows you to visualize and understand the full context and dependencies of the cluster. Select a highlight to open the **Risks** tab filtered to that risk type.
* **Risks**: Adds up the vulnerabilities, issues and findings, secrets, malware, misconfigurations, internet exposure, and untrusted images from every resource in the cluster. Expand the cluster down to namespaces and workloads, and select any count to open the findings behind it.
* **Health**: Shows each real-time protection error status in the cluster and the number of nodes it affects, including incompatibility errors, with a link to the affected endpoints.
* **Resource explorer**: Provides granular visibility into the specific assets deployed within the cluster. It includes a detailed list of discovered resources, including the namespace (when applicable), asset name, asset type, and category type.
* **Identity**: Displays the list of identities that can access this Kubernetes cluster.
* **Configurations**: Lists security configuration issues detected within the Kubernetes cluster. For each issue, you can view the severity, name, category, and creation date. You can also view the asset configuration JSON.
* **Vulnerabilities**: Details all discovered vulnerabilities found within the container images running in the cluster, as well as in the host operating systems of your Kubernetes nodes.

### Find clusters where real-time protection is incomplete

In Kubernetes, you deploy real-time protection to a whole cluster, but the agent runs separately on each node. A cluster can therefore look protected while some of its nodes have an agent that failed to deploy, or no agent at all. Those nodes have no runtime threat detection. Real-time coverage shows, for each cluster, how many nodes are protected and where deployment failed, so you can find and fix the gaps.

1. On the **Kubernetes Clusters** page, review the **Realtime coverage** column. For each cluster, the column shows:
   * The number of nodes that have a successfully deployed agent.
   * The number of agents that have deployment errors.
   * The number of nodes that have no agent.
2. The number of nodes that have a successfully deployed agent.
3. In the asset card, open the **Health** tab. The tab lists each error status and the number of nodes it affects, including incompatibility errors.
4. From the **Health** tab, go to the affected endpoints to investigate and fix the deployment errors.

### Investigate cluster risk in the Risks tab

A cluster's risk comes from everything that runs in it. A vulnerable image in one workload or an exposed secret in one namespace makes the whole cluster riskier. The **Risks** tab on the cluster asset card adds up the risk from every resource in the cluster, so you can see the true risk of the cluster in one place and trace it to the resource behind it.

The **Risks** tab totals these risk types from every resource in the cluster:

* Vulnerabilities
* Issues and findings
* Secrets
* Malware
* Misconfigurations
* Internet exposure
* Untrusted images

The tab shows risk that Cortex Cloud has already detected. It doesn't scan the cluster or change any resource. Risk data appears after posture management is deployed on the cluster.

#### To investigate a cluster's risk:

1. Go to **Modules** > **Kubernetes Security** > **Kubernetes Assets Inventory**, and select a cluster.
2. Select the **Risks** tab.
3. To narrow the view, select a value in one of the widgets at the top of the tab. The table shows only the resources that match.
4. Expand the cluster to see its namespaces, and expand a namespace to see its workloads. Each row shows the risk counts for that resource.
5. Select a count to open the findings behind it.

You can also open the **Risks** tab, already filtered:

* From the cluster highlights: On the cluster's **Overview** tab, select a highlight, such as malware or secrets detected. The **Risks** tab opens filtered to that risk type.
* From the KSPM dashboard: Select a cluster or a count in a dashboard widget. The cluster's **Risks** tab opens filtered to what you selected.

Users with a limited scope see only the clusters and resources in their scope.
