---
description: >-
  Learn how Cortex Cloud Posture Management cloud security rules detect risks
  across your environment.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Cloud security rules

Cloud security rules are a set of conditions that apply to a specific cloud, code, or host resource. They define security detection logic or XQL queries used to identify threats or misconfigurations. Cloud security rules are designed to examine specific attributes within asset configurations to determine if those configurations could lead to threats. The rules are checked against all matching assets in your environment and findings are generated if resources matching the rule criteria are found.

![image1.png](https://1107972533-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FHpcayc1yGiwVhvGJ7DK1%2Fuploads%2Fgit-blob-731bbe021b75aab2718930e6cd47c792265e6f19%2Fabdb74612457439eb2825eadb28b221df8fbfc0efc3d92be1a85d55e31754981.png?alt=media)

Cortex Cloud includes out-of the box cloud security rules and allows you to create custom cloud security rules:

| **Rule type**             | **Description**                                                                                                                                                                                                                                                                             |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Out-of-the-box (OOTB)** | <p>The out-of-the-box rules (or “Default” rules) are rule-based and heuristic-based (using AI and machine learning).</p><p>The out-of-the-box cloud security rules are based on security research, CIS benchmarks, customer requests, and Palo Alto Network’s internal threat research.</p> |
| **Custom**                | You can create custom cloud security rules and use them in rule-based cloud security policies. See LINK.                                                                                                                                                                                    |

#### Findings

Findings are pro-actively gathered from your cloud environment to provide security context and are often non-actionable on their own. For example: “Workload X is attached to a role that grants access to databases”.

For more information about findings, see [Findings and events](../../../cases-and-issues/case-concepts#UUID-a60bc445-2bc4-c90f-9b27-a08be465457d) and [Review findings](../../cases-and-issues/investigation-and-response/review-findings).

{% hint style="info" %}
### Note

Findings are only generated for OOTB rules.
{% endhint %}
