---
description: >-
  Learn how to stop threats at admission with Admission Security policies that
  detect and block Kubernetes threats before they run.
tags:
  - cortex-cloud
  - kspm
---

# Admission Security policies

### Overview

An Admission Security policy stops threats before they run in your Kubernetes clusters. When a request to create or update a resource reaches the admission controller, the policy checks the request against threat rules from the Palo Alto Networks security research team. The policy reports or blocks matching requests, and a blocked resource never runs in your cluster.

Unlike misconfiguration policies, which check how a resource is configured, Admission Security policies look for threats. They don't scan running resources or detect activity inside running containers. For runtime threat detection, use real-time protection.

### How Admission Security works

Palo Alto Networks research teams develop and continuously update the threat rules, which are grouped into three rule categories. The policy evaluates each request at admission time, before the workload reaches the Kubernetes runtime environment. A match means that the request shows the behavior that the rule category describes. A match doesn't mean that the behavior already happened in your cluster.

The following table describes each rule category and what to check before you block matching requests.

| Rule category                | What the rule category reports                                                  | Check before you block                                                                                                                                                                                              |
| ---------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **General Threat Indicator** | Workloads that show signs of malicious activity.                                | Review each issue to confirm whether the workload is one that you deployed and trust. For a trusted workload, create an exception instead of turning off the rule category.                                         |
| **Malicious Code Execution** | Workloads that attempt to run malicious code.                                   | Check whether the workloads in the issues come from your own images and deployment pipelines. Create an exception for each trusted deployment before you block, so that the policy doesn't stop a pipeline release. |
| **Socket Shell**             | Workloads that attempt to open an interactive remote shell to an external host. | Find out whether any workload that you trust needs to open a remote shell to an external host. Create an exception for that workload before you block.                                                              |

Every rule category reports issues with **Critical** severity. You can't change the severity.

In each policy, you choose one of the following actions for each rule category.

| Action                          | What happens when a request matches a rule                                      | Use when                                                                                                                            |
| ------------------------------- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Create an issue**             | Cortex Cloud allows the request and reports an issue.                           | You want to see what a rule category matches in your environment before you block anything.                                         |
| **Prevent and Create an Issue** | The admission controller blocks the request, and Cortex Cloud reports an issue. | You've reviewed the issues for a rule category, created exceptions for trusted workloads, and are ready to block matching requests. |

The policy scope decides which requests the policy evaluates. You choose the clusters, and you can narrow the scope to specific namespaces and labels.

### Prerequisites

* The cluster is onboarded with the Kubernetes Connector, with Posture Management and **Policy Enforcement by the Admission Controller** enabled.

### Create an Admission Security policy <a href="#create-an-admission-security-policy" id="create-an-admission-security-policy"></a>

**Important:** **Prevent and Create an Issue** blocks every matching create and update request in the clusters, namespaces, and labels that the policy covers, including requests from deployment pipelines. To stop blocking, change the action to **Create an issue** or create an exception.

1. Go to **Posture Management** > **Rules & Policies** > **Policies** > **Cloud Workload**.
2. Select **Create Policy**, and then select **Admission Security**.
3. Enter a unique name and description.
4.  In **Rules**, turn on each rule category that you want the policy to evaluate, and select a **Policy action** for it. For what each rule category reports and what each action does, see [How Admission Security works](#how-admission-security-works).

    Keep all three rule categories on, and start each one with **Create an issue**. Review the issues that each category reports, and create exceptions for trusted workloads. Then change the action to **Prevent and Create an Issue**. If a trusted workload matches a rule category, create an exception for that workload rather than turning off the category. The policy doesn't evaluate a category that's turned off.
5. Choose the clusters the policy covers. Optionally, narrow the scope to specific namespaces and labels.
6. Select **Done**.

### Allow a trusted deployment with an exception <a href="#allow-a-trusted-deployment-with-an-exception" id="allow-a-trusted-deployment-with-an-exception"></a>

If an Admission Security rule reports or blocks a deployment that you trust, create an exception from the issue. Within the scope of the exception, the rule no longer reports an issue or blocks the request.

When you create the exception, choose one of the following scopes.

| Exception scope             | Where the rule is suppressed                                                           | Use when                                                                                      |
| --------------------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| **Policy-Defined Scope**    | In the clusters, namespaces, and labels of the policy that the exception is scoped to. | In most cases. The exception stays limited to the resources that the policy covers.           |
| **All Kubernetes Clusters** | In every Kubernetes cluster in your organization.                                      | The deployment is trusted everywhere, such as a cluster-wide tool that runs in every cluster. |

### Manage Admission Security exceptions <a href="#manage-admission-security-exceptions" id="manage-admission-security-exceptions"></a>

The **Admission Security Exceptions** table lists every exception. For each exception, the table shows whether it's active, its scope, the policy and issue it was created from, and the policy it's scoped to. You can export the table to CSV or JSON.

To stop an exception without deleting it, disable it. A disabled exception stays in the table, but the rule reports issues again and blocks requests again if its action is **Prevent and Create an Issue**. To allow the deployment again, enable the exception.
