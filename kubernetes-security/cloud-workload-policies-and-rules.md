---
description: >-
  Configure rules and policies to detect and respond to Kubernetes workload
  security violations.
tags:
  - cortex-cloud
  - kspm
---

# Cloud workload policies and rules

### Overview

Cortex Cloud uses two building blocks to find and respond to security violations:

* **A rule** defines what counts as a violation, such as a container that runs as root or an image that contains a secret. A rule only detects. On its own, it doesn't create issues or block anything.
* **A policy** defines what happens when a rule finds a violation. It applies one or more rules to the assets you choose, at a stage of the software development lifecycle (SDLC), and sets the action: create an issue, or prevent the violation and create an issue.

A rule produces a result only when a policy includes it. If no policy includes a rule, the rule creates no issues and blocks nothing.

### Rules

A rule holds the detection logic for one kind of violation. There are two kinds:

* **Default rules** are provided by Cortex Cloud and used by the default policies.
* **Custom rules** are rules you write for checks that default rules don't cover.

A custom rule has these parts:

| Part                | Description                                                                                                                                                                                                                                                                                                                                      |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Scanner             | The scanner that runs the rule. Every time the scanner runs, it runs all rules attached to it. **Kubernetes Connector** rules inspect Kubernetes resources, such as namespaces, Deployments, and ReplicaSets, and are written in Rego. **Agentless Disk Scan** rules inspect container images. **XDR Agent** rules run Python compliance checks. |
| Rule (condition)    | The detection logic, written in Rego or Python depending on the scanner.                                                                                                                                                                                                                                                                         |
| Severity            | The severity given to issues created from this rule's findings.                                                                                                                                                                                                                                                                                  |
| Compliance controls | Optional. Links the rule to a custom compliance control, so its findings appear in the matching compliance reports.                                                                                                                                                                                                                              |

To create and manage custom rules, see [Cloud workload rules](cloud-workload-policies-and-rules/cloud-workload-rules).

### Policies

A policy has four elements:

| Element               | Description                                                                                                                                                                                                                            |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rules                 | The rules the policy evaluates.                                                                                                                                                                                                        |
| Scope                 | The assets the policy covers, such as specific asset groups or clusters. Rules are evaluated only against assets in the policy's scope.                                                                                                |
| SDLC evaluation stage | When the policy is evaluated. Available stages depend on the policy type: **CI** (a pipeline builds the artifact and pushes it to a registry), **Deploy** (the artifact is deployed to run), or **Runtime** (the artifact is running). |
| Action                | What happens when a rule detects a violation: **Create an Issue**, or **Prevent and Create an Issue**.                                                                                                                                 |

#### Policy types

| Type               | Detects                                                                                                                                                                                                                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Misconfiguration   | Workload configurations that break security standards or your organization's guidelines. Can include default and custom rules.                                                                                                                                                             |
| Malware            | Malicious files in workloads.                                                                                                                                                                                                                                                              |
| Secret             | Sensitive data, such as API keys and credentials, in workloads.                                                                                                                                                                                                                            |
| Trusted image      | Images that come from untrusted sources or may have been tampered with.                                                                                                                                                                                                                    |
| Admission Security | Threats in requests to create or update Kubernetes resources, grouped into categories such as container escapes and cryptominers. See [Admission Security policies](cloud-workload-policies-and-rules/cloud-workload-policies/manage-cloud-workload-policies/admission-security-policies). |

#### Issues

When a rule in a policy detects a violation, the policy creates an issue. Cortex Cloud resolves the issue automatically when the finding no longer applies to the asset, or when the asset is removed from the inventory.

### Prevention

**Prevent and Create an Issue** blocks the violation and also creates an issue. Where it can block depends on the stage:

* **In Kubernetes clusters:** the Kubernetes Connector's admission controller blocks a workload whose image violates the policy. This requires the Kubernetes Connector with **Policy Enforcement by the Admission Controller** turned on. Prevention applies only to Kubernetes workload images. For any other asset in the policy's scope, the policy creates an issue instead.

Prevention affects only new deployments and updates. Workloads that are already running aren't removed or stopped; their violations appear as issues.

{% hint style="warning" %}
**Important**

Start with **Create an Issue**, and review the issues before you switch a policy to **Prevent and Create an Issue**. Blocking a deployment you didn't expect can break applications and pipelines.
{% endhint %}

For the full list of what the admission controller evaluates, see [Cloud workload preventive action](https://cortex-docs.paloaltonetworks.com/kubernetes-security/cloud-workload-policies-and-rules/cloud-workload-policies/cloud-workload-preventive-action).
