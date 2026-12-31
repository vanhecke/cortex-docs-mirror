# Cloud security rules
> Learn how Cortex cloud security rules detect risks across your environment.
Applies to: CLOUD-PM CLOUD-RT
Other versions: XSIAM `../../cloud-security/rules-and-policies/cloud-security-rules-and-policies/cloud-security-rules.md`
src: cortex-cloud-posture-management/rules-and-policies/cloud-security-rules-and-policies/cloud-security-rules, cortex-cloud-runtime-security/rules-and-policies/cloud-security-rules-and-policies/cloud-security-rules

Cloud security rules are a set of conditions that apply to a specific cloud, code, or host resource. They define security detection logic or XQL queries used to identify threats or misconfigurations. Cloud security rules are designed to examine specific attributes within asset configurations to determine if those configurations could lead to threats. The rules are checked against all matching assets in your environment and findings are generated if resources matching the rule criteria are found.

Cortex includes out-of the box cloud security rules and allows you to create custom cloud security rules:

[only CLOUD-PM]

| **Rule type** | **Description** |
|---|---|
| **Out-of-the-box (OOTB)** | The out-of-the-box rules (or “Default” rules) are rule-based and heuristic-based (using AI and machine learning).
The out-of-the-box cloud security rules are based on security research, CIS benchmarks, customer requests, and Palo Alto Network’s internal threat research.
|
| **Custom** | You can create custom cloud security rules and use them in rule-based cloud security policies. See LINK. |

[/only]

[only CLOUD-RT]

| **Rule type** | **Description** |
|---|---|
| **Out-of-the-box (OOTB)** | The out-of-the-box rules (or “Default” rules) are rule-based and heuristic-based (using AI and machine learning).
The out-of-the-box cloud security rules are based on security research, CIS benchmarks, customer requests, and Palo Alto Network’s internal threat research.
|
| **Custom** | You can create custom cloud security rules and use them in rule-based cloud security policies. See [Create and manage cloud security rules](../../cloud-security/rules-and-policies/cloud-security-rules-and-policies/create-and-manage-cloud-security-rules.md). |

[/only]

#### Findings

Findings are pro-actively gathered from your cloud environment to provide security context and are often non-actionable on their own. For example: “Workload X is attached to a role that grants access to databases”.

[only CLOUD-PM]

For more information about findings, see [Findings and events](../../cases-and-issues/case-concepts.md) and [Review findings](../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/review-findings.md).

[/only]

[only CLOUD-RT]

For more information about findings, see Findings and events and Review findings.

[/only]

**Note:**
Findings are only generated for OOTB rules.
