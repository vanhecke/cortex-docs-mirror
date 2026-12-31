# VM images assets
> View and investigate virtual machine image assets in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
src: cortex-xsiam/detect-investigate-and-respond-to-threats/asset-management/asset-classes/compute-assets/vm-images-assets, cortex-xdr/detect-investigate-and-respond-to-threats/asset-management/asset-classes/compute-assets/vm-images-assets, cortex-cloud-posture-management/cloud-inventory-and-environment/asset-classes/compute-assets/vm-images-assets, cortex-cloud-runtime-security/asset-managment/asset-classes/compute-assets/vm-images-assets

[only XSIAM CLOUD-PM CLOUD-RT]

The VM images inventory lists the machine images Cortex discovers in your connected cloud accounts. Use it to see which operating systems and architectures your images use and whether they are public or shared. You can also review their vulnerabilities and compliance results, and see which VM instances were created from each image.

Cortex scans VM images without an agent, so scanning doesn't affect your workloads. To scan an image, Cortex takes a snapshot of the image's disk and scans it in a separate scanning environment. Scans look for software packages, vulnerabilities, malware, secrets, and compliance issues.

[/only]

[only XDR]

_The VM images assets inventory provides insight into the risks and vulnerabilities of your VM images._

Cortex VM image scanning is an agentless scanning feature that enables you to inspect the risks and vulnerabilities of a cloud workload without installing an agent or affecting the execution of your workload.

Agentless scanning of VM images is automatically enabled upon onboarding a cloud account to Cortex Cloud. Disabling this feature prevents VM images on your account from being scanned for vulnerabilities and risks, reducing your account's overall security coverage.

[/only]

Cortex Agentless scanning includes private virtual machine images across the following major cloud platforms:

[only XSIAM CLOUD-PM CLOUD-RT]

* **Amazon Web Services (AWS)**: Private Amazon Machine Images (AMIs)
* **Microsoft Azure**: Azure Compute Gallery image versions and managed images
* **Google Cloud Platform (GCP)**: Custom Compute Engine images
* **Oracle Cloud Infrastructure (OCI)**: Custom images
* **Alibaba Cloud**: ECS custom images

[/only]

[only XDR]

* **Amazon Web Services (AWS):** Cortex exclusively scans private Amazon Machine Images (AMIs).
* **Microsoft Azure:** Scanning is limited to private gallery versioned Images.
* **Google Cloud Platform (GCP):** Cortex Cloud supports scanning of private VM images.

[/only]

After you onboard your cloud account, it is continuously scanned regardless of how many workloads are under that account. Whether you add or remove hosts and containers, agentless scanning keeps your workload’s security issues visible.

**VM images assets inventory**

To access VM images assets, go to **Inventory**, select **All Assets** → **Compute** → **VM Images**.

The VM images assets page includes a dashboard and an inventory table.

[only XSIAM CLOUD-PM CLOUD-RT]

**VM images dashboard**

* **Cloud Provider**: Number of VM images on each cloud provider
* **OS Distribution**: Number of VM images for each operating system distribution. For example, Ubuntu, Amazon Linux, or Red Hat Enterprise Linux
* **Architecture:** Number of VM images for each CPU architecture. For example, `x86_64` or `arm64`

[/only]

**VM images asset table**

[only XSIAM CLOUD-PM CLOUD-RT]

The following table describes the default exposed properties of the VM images asset table.

| Column | Description |
|---|---|
| Name | Name of the VM image, as reported by the cloud provider |
| Provider | Cloud provider that hosts the VM image. |
| Operating System | Operating system family of the VM image. For example, Linux or Windows |
| OS Version | Release or kernel version of the operating system |
| OS Distribution | Operating system distribution. For example, Ubuntu, Amazon Linux, or CentOS |
| Image OS | Full description of the VM image's operating system |
| Realm | Cloud account, project, or subscription that owns the VM image |
| Region | Cloud provider region where the VM image is stored. For example, `us-east-1` |
| Last Observed | Time Cortex last observed the VM image. The table is sorted by this column, newest first. |
| First Observed | Time Cortex first discovered the VM image |
| Architecture | CPU architecture of the VM image. For example, `x86_64` or `arm64` |
| Size | Size of the VM image |
| Created At | Time the VM image was created in the cloud provider |
| Tags | Cloud tags or labels on the VM image |

The following additional properties are available from the column picker:

| Column | Description |
|---|---|
| Scanners | Cortex scanners that have scanned the VM image. For example: Agentless Disk Scanner |
| Last Scan | Time of the most recent completed scan of the VM image |
| Asset ID | Unique ID of the VM image in the asset inventory |
| Visibility | Whether the VM image is public or private |
| Is Shared | Whether the VM image is shared with other accounts |

[/only]

[only XDR]

The following table describes the default exposed properties of the VM images asset table. Select the column picker to view additional properties.

| Column | Description |
|---|---|
| Provider | Cloud Account Provider |
| Name | Name of the VM image |
| Region | Geographical location within a cloud provider's infrastructure where that VM image is located |
| Architecture | Architecture of the VM image. For example: x86\_64 |
| Image OS | The OS distribution version. For example: 2020 or 20 |
| OS Distribution | Operating System distribution details |
| Operating System | Operating System on the VM image |
| OS version | Version of the operating system |
| Tags | User-defined label to correlate VM images and Instances |
| Size | Size of the VM image in bytes |
| Created At | The time when the VM Image was created in the Cloud provider |
| First Observed | The first scan time of the VM image |
| Last Observed | The last scan time of the VM image |
| Scanners | List of scanners that have successfully scanned the Core Image asset. As the core image can be scanned by multiple scanners, the values are stored as a concatenated string of all scanner types. If no scanner data exists in the database, the default value is an empty array. This column is hidden from the default view.
**Note**
The data in the Scanners column is accurate only for Core Image assets. Ignore the Scanners value for assets categorized as Registry, Build, or Runtime images, as it may not reflect an accurate scan status.
|
| Last Scan | The Last Scan time reflects the most recent scan across all scanners for a Core Image. If no scan data is available in the database, the default value is 0. This column is hidden from the default view.
**Note**
The Last Scan value is only accurate for Core Image assets; ignore the Last Scan values for Registry, Build, and Runtime images, as they may be incorrect.
|

[/only]

**VM images asset details**

The VM image asset card provides a unified view of a VM image, consolidating VM details and related configuration issues and vulnerabilities found during VM image scanning.

**Ask the AppSec agentic assistant agent**

From the **VM Images** table, right-click a VM image > **Open in Agentic Assistant** > select **Application Security** from the agents menu, and query VM image specific insights. This action is also available from the VM image side panel.

**Asset card tabs**

*   **Overview tab:** Displays a high-level summary of the VM image including OS details, findings, cases, VM scan information, and the relationship graph between the VM instance and the VM image.

[only XSIAM CLOUD-PM CLOUD-RT]

### Note
If the VM image is not used to create any VM instance, the graph section will show no results. This feature enables you to precisely identify the registry and repository source of any running image, directly linking runtime security findings to their origin. As a result, you can answer audit and security questions, such as determining which registry images are currently deployed in runtime.

* **Configurations tab:** Lists all the cloud configuration issues seen during the VM image scanning. The **Asset Configuration JSON** section provides details of the VM image in JSON format.
* **Vulnerabilities tab:** Lists the vulnerability findings during VM image scans as well as the packages with related vulnerabilities found during VM image scans.

[/only]

[only XDR]

    > **Note:**
    >
    > If the VM image is not used to create any VM instance, the graph section will show no results. This feature enables you to precisely identify the registry and repository source of any running image, directly linking runtime security findings to their origin. As a result, you can answer audit and security questions, such as determining which registry images are currently deployed in runtime.
* **Configurations tab:** Lists all the cloud configuration issues seen during the VM image scanning. The **Asset Configuration JSON** section provides details of the VM image in JSON format.
* **Vulnerabilities tab:** Lists the vulnerability findings during VM image scans as well as the packages with related vulnerabilities found during VM image scans.

[/only]
