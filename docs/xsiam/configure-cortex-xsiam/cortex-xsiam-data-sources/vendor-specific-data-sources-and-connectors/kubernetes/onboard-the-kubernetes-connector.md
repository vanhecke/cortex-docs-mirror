# Onboard the Kubernetes connector

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Kubernetes > Onboard the Kubernetes connector
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/kubernetes/onboard-the-kubernetes-connector
Products: cortex-xsiam
Summary: Use Kubernetes data with Cortex XSIAM.
> **Note:** **License**
>
> **Note:** This feature is included with a Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM license that has the Cloud Runtime Security add-on.

Follow this wizard to deploy your Kubernetes Connector. The Kubernetes onboarding wizard is designed to facilitate the seamless setup of Kubernetes data into Cortex XSIAM. The guided experience requires minimal user input; simply select the capabilities that fit your needs and download the custom installer file. For full control of the setup, you can use the advanced settings. Based on the onboarding settings, Cortex XSIAM then creates a custom installer file for running in your Kubernetes environment. This file, once executed in your Kubernetes environment, grants Cortex XSIAM the necessary permissions to collect the data. The installer file must be executed in your Kubernetes environment to complete the onboarding process. The connector then appears in Kubernetes Connectors.

1. Navigate to **Settings → Data Sources & Integrations** and click **+ Add New**.
2. Search for **Kubernetes**, then hover over it and click **Add**.
3. In the Kubernetes Connect onboarding wizard, enable the solutions that fit your needs:
   * **Posture Management**: (Enabled by default) A lightweight posture management solution for continuous discovery, policy enforcement, and proactive scanning of vulnerabilities, secrets, malware, compliance, and misconfigurations.
   * **Realtime Protection**: A solution that monitors workloads in real time to detect and block malicious activity, instantly preventing attacks as they happen.
4.  (Optional) Click **Edit** to configure advanced settings and then click **Apply Changes**:

    * **Posture Management**:

- Scan Cadence (Hours): Define how often to scan (from every one to 24 hours). Default is 12 hours.
- Policy Enforcement by the Admission Controller: Select to allow enforcement policies to be configured, ensuring that only compliant resources are admitted into the cluster.
- Registry Scanning (OpenShift Only): **All (Default)** Scans all container images, including all versions (tags), in all discovered repositories.
- Registry Scanning (OpenShift Only): **Latest tag**: Scans only images tagged 'latest' in all discovered repositories.
- Registry Scanning (OpenShift Only): **Day modified**: Scans container images created or modified in the last few days. You can select a range of up to 90 days for the scan. The default is set to 7.

    * **Realtime Protection**:

    > **Note:**
> This option is not supported for Fargate.

    > **Note:**
> Enabling Realtime Protection installs the agent on your Kubernetes clusters as a DaemonSet.

- Node Selector: Enter node labels to have the agent run on nodes that match the node labels. Ensure that you use the `key:value` format.**Note**Duplicate keys are not allowed.
- Run on all nodes (Including Master)/Run only on master node: Select one of the options.
- Endpoint tags: Select endpoint tags to assign to agents during installation. You can refer to the full list of tags under All endpoints after the agent installation is complete.
- Deployment Platform: Standard
- Deployment Platform: Bottlerocket OS
- Deployment Platform: Google GCOS
- Deployment Platform: OpenShift
5. (Optional) Click **Edit Profile** to customize the Kubernetes Connector's profile:

- Profile Name: A profile name is automatically generated, including the date and time of creation. You can manually change the profile name.
- Version: 2.0.*- Current series with private registry support and on-demand scanning*
- Version: *1.4.* - Legacy series
- Cluster Resource Identifier: (Optional) Enter the Kubernetes cluster resource identifier. If you do not specify the resource identifier, the installer will identify the cluster on its own.**Note**For Fargate, you must provide the cluster resource identifier. The format of the identifier is `arn:aws:eks:::cluster/`.
- Namespace: Enter the name for the Kubernetes namespace. The default is "panw".To ensure proper data parsing in an AWS Fargate environment, a Fargate Profile must be explicitly configured for the namespace where the connector is installed (typically panw) and for the kube-system namespace if the cluster is fully Fargate-based. Because the system identifies Fargate clusters by scanning for active workloads during deployment, a Fargate profile that contains no running pods will not be recognized as such. Furthermore, since this detection occurs at installation, any transition from EC2 to Fargate requires an agent update to trigger a new scan and ensure the environment is correctly identified and monitored.
- Proxy Gateway: **Proxy IP**: The full IP address and port number for your HTTP proxy server. For example: `192.168.1.1:8080`
- Proxy Gateway: **Authentication**: Select None or Basic. Enter the username and password for a proxy user account that has permission to pass traffic to the Kubernetes cluster.

**Note**
Basic authentication is only supported in Posture Management. If deploying Realtime Protection, select None .
- Auto Upgrade: **Latest Available Version (GA)**: Automatically upgrade to the newest version as soon as it is released to gain immediate access to all new features.
- Auto Upgrade: **One release before the latest one (N-1)**: Maintain a policy to always remain one version behind the latest available release.
> If you install the latest version but select the N-1 strategy, this policy will take effect starting from the next upgrade cycle (it will not immediately downgrade your current installation).If you choose an older version and keep the latest strategy, the latest version will be installed.
Select Advanced to customize the upgrade schedule. Define whether to be upgraded immediately or to delay the upgrade by a specified number of days. You can then specify the preferred day and time for the upgrade to be applied.
 |

6. Click **Generate**.
7. To complete the onboarding of the Kubernetes Connector, follow the steps under **How do I install?**
8. Verify the deployment succeeded when you see **Status: Deployed**. When the Kubernetes Connector is deployed, the initial discovery scan is started, and the connector appears in **Data Sources & Integrations → Kubernetes → Kubernetes Connectors**.
