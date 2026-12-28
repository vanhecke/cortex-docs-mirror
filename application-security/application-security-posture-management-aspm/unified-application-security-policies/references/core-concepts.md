---
description: The building blocks of a Unified Application Security policy.
tags:
  - cortex-cloud
  - appsec
---

# Reference: Core concepts

This section defines the building blocks of a Unified Application Security Policy. All workflows, tenant (UI), API, CLI, and IDE, share these concepts

### Policy types

Every policy belongs to one of three types. The policy type determines the available finding types, condition filters, and triggers

| Policy type                      | Description                                                                                                                                                                                                                                                                                                                                                                                                            |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Code scanners**                | Scans code and container images for security issues throughout the development lifecycle. Covers code scanning (SAST, SCA (CVE vulnerabilities, license, package operational risk, malicious packages), IaC, Secrets, dynamic application testing (DAST) and image scanning (vulnerabilities, secrets, malware, image misconfigurations) across IDE, pre-receive, PR, CI, CI image, registry image, and periodic scans |
| **CI/CD Configuration scanners** | Scans CI/CD and Version Control System (VCS) environments for insecure configurations, and evaluates attestation results. Restricts finding types to **CI/CD Risks** and **Attestation**, and triggers to **Periodic** scan only                                                                                                                                                                                       |
| **Drift Detection scanner**      | Scans cloud environments to detect configuration drift between deployed resources and their IaC definitions. Restricts finding types to IaC Drift only and triggers to **Periodic** scan only                                                                                                                                                                                                                          |

{% hint style="info" %}
### Note

The Policy Type selection determines the available configuration options for conditions, filters, and triggers.
{% endhint %}

### Finding types

Each policy must include at least one finding type. These are narrowed down based on the policy type you select:

* **Code scanners:** Includes Vulnerabilities, Secrets, IaC Misconfigurations, Code Weaknesses (SAST), License Issues, Operational Risks, Malicious Package, Dynamic application testing (DAST), Malware, and Image Misconfigurations
* **CI/CD Configuration scanners:** Restricted to CI/CD Risks and Attestation
* **Drift Detection scanner:** Restricted to IaC Drift findings

{% hint style="info" %}
### Note

For a full description of each finding type and its applicability (Code vs. Image), refer to [Reference A: Finding type details](reference-a-finding-type-details).
{% endhint %}

### Condition filters

Filters allow you to narrow the scope of matched findings (e.g., by severity, CVSS score, or specific AppSec rules)

* **Common filters:** All finding types support filters such as Severity and Backlog Status
* **Type-specific filters:** Each finding type has unique filters such as fix availability or exploitability (EPSS/KEV) for Vulnerabilities, validity for Secrets, and compliance standards for IaC
* **Logical groups (AND/OR):** Filters can be combined into groups where **AND** logic applies within a group and **OR** logic applies between multiple groups
* **Periodic-only finding types**: CI/CD Risks, Drift, and Attestation are evaluated only by the Periodic Scan trigger. These finding types cannot share an AND group with other finding types. Place them in a separate group joined with OR
* **Reachability filter**: Vulnerabilities, Operational Risks, and Malicious Package findings support a **Reachability** filter. A Reachability condition is evaluated only by the Periodic Scan trigger, and requires package reachability to be enabled in the Application Security scan settings

{% hint style="info" %}
### Note

For a complete list of all available filters by category, as well as logical groups, refer to [Reference B: Condition filters and logic](reference-b-condition-filters-and-logic).
{% endhint %}

### Grace period (Vulnerabilities only)

You can define a remediation window (1–365 days) for vulnerability findings. During this window, any configured Block actions are suspended, allowing developers time to fix the issue without halting the pipeline. The Create Issue action continues to function normally so that the risk is tracked immediately.

{% hint style="info" %}
### Note

To understand the specific calculation logic and how grace periods align with your organization’s SLAs, refer to [Reference E: Grace period logic and configuration](reference-e-grace-period-logic-and-configuration).
{% endhint %}

### Scope

Scope defines the asset boundaries and the context in which the policy is evaluated. Implicit asset mapping: You do not manually choose a scope table. Instead, the selection of Policy Type automatically loads the underlying asset context:

* **Code scanners**: Scope to code repositories and image registries
* **CI/CD Configuration scanners**: Scope to CI/CD pipeline configurations
* **Drift Detection scanner**: Scope to cloud assets and their associated IaC definitions

The following configuration options are available within the policy wizard:

* **Asset Groups:** Select one or more pre-configured asset groups to target specific repository collections. If none are selected, the policy applies globally to all assets within that policy type domain
*   **Applications:** Use Scope-Based Access Control (SBAC) to target specific applications for filtered evaluation, targeted visibility, and delegated enforcement per business unit

    * **Filtered evaluation**: Policies only evaluate findings from assets within the selected boundary; outside assets are excluded
    * **Targeted visibility**: Users see the Urgency distribution and findings only for their assigned application, not the entire organization
    * **Delegated enforcement**: Prevention policies scoped to an application boundary enforce only against assets within that boundary, enabling delegated shift-left enforcement per business unit

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>Application scoping is currently not supported for Build Images</p></div>

For a complete breakdown of which specific asset types can be filtered under each policy category, refer to [Reference C: Scope mapping details](reference-c-scope-mapping-details).

### Triggers and actions

Triggers define when the policy evaluates findings, and actions define what happens when a match is found

* **Proactive triggers**: Pre-Receive Scan, PR Scan, CI Code Scan, and CI Image Scan can block a push, a merge, or a build before it reaches production
* **Reactive triggers**: Periodic Scan and Registry Image Scan evaluate existing findings and create issues for remediation
* **Actions**: Depending on the trigger, you can Block PR, Block CI, or Block a push; post a PR Comment; Report CI results to the Cortex CLI; Report results in the IDE or at push time; or Create an issue with an Override Severity setting
* **Override issue severity**: When configuring the **Create an Issue** action, the issue inherits the native severity of the finding. You can use the **Override Severity** option to force a specific severity level for that issue. Override Severity is available for all policy types
* **Shift-left triggers**: IDE scans report policy-matched findings in the IDE before code is committed. Pre-receive scans block a push that contains a secret before the secret reaches the remote repository. The wizard offers pre-receive scans for Secrets findings. With Report, the push is accepted and the finding is reported to the developer. With Block, the push is rejected. Pushes to repositories outside the policy scope are not affected
*   **Image triggers**: **CI Image Scan** and **Registry Image Scan** evaluate **container images**. They are the only triggers that evaluate **Malware** and **Image Misconfigurations**

    * For a condition group that contains only Image Misconfigurations, the platform rejects PR Scan, CI Code Scan, Periodic Scan, IDE Scan, and Pre-Receive Scan
    * CI Image Scan supports Block CI and Create an issue
    * Registry Image Scan supports Create an issue

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h4>Note</h4><p>Image triggers have no default issue severity. When you select Create an issue on CI Image Scan or Registry Image Scan, select a severity for that trigger before you continue. [UNCONFIRMED]</p></div>

To see which actions are supported for each trigger, refer to [Reference D: Trigger and actions mapping](reference-d-trigger-and-actions-mapping).

### Code to cloud context

Each trigger combination produces a different outcome in the code to cloud lifecycle:

* **PR Scan + Block PR (proactive):** The vulnerability is blocked before merging into the protected branch. The vulnerability never reaches the protected branch, zero blast radius. No issue is created unless the **Create Issue** action is also enabled. Blocking a vulnerability at PR scan denies the attacker the deployed attack surface entirely
* **CI Scan + Block CI (proactive):** The vulnerable artifact is blocked before deployment to prevent the vulnerability from reaching production
* **Periodic Scan + Create Issue (reactive):** Issues are created and receive Urgency classification based on deployment context such as Internet Exposed or Business Criticality derived from code to cloud tracing. Prioritize remediation by Urgency level (Top Urgent first), not by severity alone. For more on Urgency refer to [Urgency](../../urgency)

### Policy evaluation and Urgency

Once a policy is triggered and an issue is created, the system determines its impact

* **Unified evaluation:** The engine evaluates all findings against active policies and either deduplicates matches into a single centralized issue or creates individual issues per policy
* **Urgency classification:** Resulting issues are automatically assigned an Urgency level based on dynamic code to cloud context to help prioritize remediation beyond static severity

For the technical rules governing how multiple policy matches are handled, and the detailed calculation logic for Urgency scores, refer to [Reference F: Engine evaluation and Urgency logic](reference-f-engine-evaluation-and-urgency-logic).

### Retention of PR and CI scan findings

Findings produced by PR scans and CI scans remain active for a retention period. After this period, unresolved findings are automatically marked as inactive, so they do not accumulate after the code that produced them changes. Findings from periodic scans are not affected.

To set the retention period, go to **Settings > Configurations > Application Security > Issues and Finding Configurations**. In the Findings card, under **PR & CI finding retention**, select a Retention period of 7, 14, 30, 45, 60, or 90 days. The default is 30 days. Changes apply only to future scans.

### Policy exceptions

An exception rule stops a policy's actions for the findings it matches, even when the policy's conditions and scope match. A rule applies either to all Application Security policies (global) or only to the policies it is attached to. A rule must be approved before it takes effect, and it stops applying when its end date passes.

* An action is suppressed for a finding only when every policy that would take that action has a matching, active exception rule. A rule attached to one of two matching policies does not stop the other policy
* A rule's scope is fixed to the scope-based access (SBAC) of the user who last saved it
* Backlog status condition: An exception rule can match findings by Backlog Status, so you can except findings that existed before scanning started (Backlog) while policies continue to enforce on newly introduced findings (New)
* Exception rules do not suppress detection. Matching findings remain in finding inventories

To create and manage exception rules, see [appsec-policy-exceptions](../appsec-policy-exceptions "mention").

<br>
