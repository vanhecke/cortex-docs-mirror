# Install the Cortex XDR Agent for Kubernetes Hosts

Path: Cortex XDR Agent Administrator Guide > Cortex XDR Agent for Linux > Install the Cortex XDR Agent for Kubernetes Hosts
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent/9.4-cortex-xdr-agent-admin-guide/cortex-xdr-agent-for-linux/install-the-cortex-xdr-agent-for-kubernetes-hosts
Products: cortex-xdr-agent, cortex-xdr-agent-9.4
Summary: How to install the Cortex XDR agent on a Kubernetes host.
You can deploy the Cortex XDR agent for Linux on Kubernetes Clusters as a DaemonSet on any Kubernetes cluster. To deploy the agent, you first create a Cortex XDR agent YAML installation package in Cortex XDR, which allows you to configure attributes such as namespace default value and nodeselector. Once the Kubernetes agent is running on the endpoint, the agent offers the same protection capabilities and operates as any standard Cortex XDR agent for Linux. Cortex XDR issues a license for every node on which the agent is running, and will revoke the license once the agent is removed or the node is deleted. The Cortex XDR management console displays the Kubernetes Cluster and includes in the causality card a visual indication on processes that are running within containers, including information about the container itself such as its name, ID, image, etc.

> **Warning:** ### Warning
>
> **Warning:** Palo Alto Networks supports only Cortex XDR agent deployments carried out with the original YAML installation package generated directly from the Cortex XDR management console and carried out as a DaemonSet. If you attempt to edit the YAML settings after you created the package, the installation could fail or cause the agent to display unexpected behavior.

The Helm Installer package may be used for fresh installations and upgrades of agents running on Kubernetes clusters.

**Prerequisites**

- Requirements: A Cortex XDR agent 7.9 or later.
- Requirements: Agents with the Cloud Optimized agent type: Cortex XDR agent 9.4 or later.
- Requirements: To enable User Space operation mode you must deploy YAML installer for Cortex XDR agent 7.7 or later.
- Requirements: A Cortex XDR Cloud per Host license.
- Requirements: A supported Kubernetes deployment according to cloud provider and OS (both docker and containerd). See also Kubernetes platforms supported with Cortex XDR and Cloud platforms supported.
- Requirements: Managed Kubernetes, such as GKE Autopilot, are supported from Cortex XDR agent version 9.0.
- Requirements: For **GKE Autopilot** running a privileged workload requires adding the path `(Palo-Alto-Networks/cortex-agent/*)` to the corresponding allowlist file to an AllowlistSynchronizer custom resource. Then deploy the AllowlistSynchronizer to your cluster. For more details, visit [https://cloud.google.com/kubernetes-engine/docs/how-to/run-autopilot-partner-workloads#create-allowlistsynchronizer](https://cloud.google.com/kubernetes-engine/docs/how-to/run-autopilot-partner-workloads#create-allowlistsynchronizer)
- Limitations: You cannot upgrade, uninstall, or change the management server of a Cortex XDR agent running on Kubernetes Clusters directly from the Cortex XDR management console. These actions must be performed from your Kubernetes cluster.
- Limitations: If the Kubernetes clusters are based on Google Cloud Container-Optimized OS (COS), on some Google COS milestones, the Cortex XDR agent operates in asynchronous mode, due to kernel configuration limitations.
- Kernel Mode (KM) is not supported, due to restrictions on loading third-party kernel modules.
- Cortex XDR agent deployment in a COS environment will enforce User Space Mode (overriding the settings in the profile).
- Limitations: Kernel Mode (KM) is not supported, due to restrictions on loading third-party kernel modules.
- Limitations: Cortex XDR agent deployment in a COS environment will enforce User Space Mode (overriding the settings in the profile).
- Limitations: If the Kubernetes clusters are based on Red Hat OpenShift Container Platform with RHCOS, on some RHCOS versions, the Cortex XDR agent operates in asynchronous mode without its kernel module support due to kernel configuration limitations.
- Kernel Mode (KM) is not supported, due to restrictions on loading third-party kernel modules.
- Cortex XDR agent deployment in an RHCOS environment will enforce User Space Mode (overriding the settings in the profile).
- Limitations: Kernel Mode (KM) is not supported, due to restrictions on loading third-party kernel modules.
- Limitations: Cortex XDR agent deployment in an RHCOS environment will enforce User Space Mode (overriding the settings in the profile).
- Limitations: GKE Autopilot, as a managed platform, does not allow running live terminal instances or initiate remote script execution.
- Limitations: If you are installing Cortex XDR alongside Prisma Cloud Compute, you must disable Runtime protection in Prisma Cloud Compute for as long as the two agents are working together. You can do so by either deleting any Runtime policy that exists in Prisma Cloud Compute, or moving Prisma Cloud Compute policies to **Runtime Disabled**.
From the Prisma Cloud Compute console, go to **Defend** → **Runtime** and delete or move all policies to **Disable** accordingly (Container policy, Host policy, Server policy, App-Embedded policy).
- Limitations: Installing Cortex XDR within Kubernetes in Docker (or any other container) is not supported.
- Limitations: Installing Cortex XDR on Kubernetes version 1.30 and below requires one of the following actions:
- Run the 'kubectl apply' command with the flag: --validate = false
- Remove the following from the deamonset.yaml file: appArmorProfile: type: Unconfined
- Limitations: Run the 'kubectl apply' command with the flag: --validate = false
- Limitations: Remove the following from the deamonset.yaml file:
appArmorProfile: type: Unconfined

To install the agent on your cluster

> **Note:** ### Note
>
> **Note:** Setting up the system and creating installation packages can be found in the Install and Manage endpoints section in the documentation for your license.

1. Download the Cortex XDR agent YAML installation file from Cortex XDR.
2. Copy the YAML file to the Kubernetes cluster you want to deploy it on.
3. Log on to your Kubernetes cluster.
4.  Deploy the YAML file. Run a standard YAML installation command line.

    For example, `kubectl apply -f cortex-xdr.yaml`

    > **Note:**
> NoteFor GKE Autopilot: If there is a timing issue during installation (GKE Warden constraints violations), the YAML installation command should be repeated.

5. Verify the agents are running.
   1. Run `kubectl get pods -A -o wide`, and verify the Cortex XDR agent pod is running on your target node(s).
   2. Run `cat /proc/$(pidof pmd)/maps | grep bpfec`, and verify the agent is running in user space mode by checking the operational status.
   3. For agents with the Cloud Optimized agent type, verify that the **Agent Type** field in **All Endpoints** shows **Cloud Optimized**.
6.  Use the Cortex XDR Agent for Kubernetes.

    To learn more, refer to [Use the Cortex XDR agent for Linux](use-the-cortex-xdr-agent-for-linux.md).

To upgrade the agent on your cluster

* To upgrade the agent you must create a new YAML installation file from the Cortex XDR management console and re-install the agent.

To uninstall an agent from the cluster

1. Uninstall the agent from your Kubernetes cluster.
2. To uninstall the agent, remove the DaemonSet using the standard command line, for example: `kubectl delete -n cortex-xdr daemonset/cortex-agent`.
