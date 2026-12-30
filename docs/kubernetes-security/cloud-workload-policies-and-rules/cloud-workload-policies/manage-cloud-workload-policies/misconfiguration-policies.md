# Misconfiguration policies

Path: Kubernetes Security > Cloud workload policies and rules > Cloud workload policies > Manage cloud workload policies > Misconfiguration policies
Source: https://cortex-docs.paloaltonetworks.com/kubernetes-security/cloud-workload-policies-and-rules/cloud-workload-policies/manage-cloud-workload-policies/misconfiguration-policies
Products: cortex-cloud, kspm
Summary: Find workloads that are configured against security standards or your organization's guidelines, and block them at admission.
### Overview [](#overview)

A misconfiguration policy checks how workloads are configured, for example, whether a container runs as root or mounts the host file system. It evaluates default and custom rules against the assets in its scope and creates an issue, or blocks the workload and creates an issue, when a rule matches.

Misconfiguration policies are evaluated only at the **Runtime** stage. On clusters onboarded with the Kubernetes Connector, the admission controller enforces the **Prevent and Create an Issue** action. Blocking requires **Policy Enforcement by the Admission Controller** to be turned on for the cluster.

### Before you start [](#before-you-start)

* To block workloads, turn on **Policy Enforcement by the Admission Controller** for the cluster. See [Onboard the Kubernetes Connector](https://cortex-docs.paloaltonetworks.com/kubernetes-security/onboard-the-kubernetes-connector).
* To scope the policy to specific assets, create an asset group first. Asset groups contain compute assets only. A group defined by a filter is dynamic, so assets that match later are added automatically. A group of manually selected assets is static.
* For Kubernetes policies that prevent, dynamic asset groups support these attributes:
  * Kubernetes Resource Cluster, Namespace, Labels, Category, and Creation Time
  * Kubernetes Resource Name

### Create a misconfiguration policy [](#create-a-misconfiguration-policy)

1. Go to **Posture Management** → **Rules & Policies** → **Policies** → **Cloud Workload**.
2. Select **Create Policy**, and then select **Misconfiguration**.
3. Enter a unique name and a description. The evaluation stage is **Runtime**.
4. Select **Next**, and add the rules to evaluate.
5.  Set the rule severity, the policy action, and remediation guidance as needed.

> **Warning:** **Important**
>
> Start with **Create an Issue** and review the results before you select **Prevent and Create an Issue**. Prevention blocks new and updated workloads that match. It doesn't affect workloads that are already running.

6. For the scope, select **Asset Groups** or **Default Asset Scopes**.
7. Select **Done**.

The policy summary updates as you configure the general settings, rules, and scope.
