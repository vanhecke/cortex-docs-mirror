---
description: Review raw license findings to audit scanner coverage and policy gaps.
tags:
  - cortex-cloud
  - appsec
---

# Understand license micompliance findings

A license miscompliance finding is the raw output of the Cortex Cloud license scanner: one record stating that one open-source package carries one license that matched one detection rule. Findings exist before policy evaluation, which makes the **Findings** tab of the **Licenses** page the only surface that answers three questions the issues table cannot — whether the license scanner is running everywhere it should, which detections a policy suppressed or never matched, and why the finding count is higher than the issue count.

License miscompliance findings are potential licensing vulnerabilities in your open-source software packages. These findings allow you to assess and analyze your package license compliance. Promoting these findings to issues allows you to address license non-compliance. This ensures compliance with licensing requirements and maintain the integrity of your software supply chain.

The **Licenses** **Findings** table is a filtered instance of the broader **Findings** table found under **Cases & Issues**, meaning it exclusively displays findings categorized as license miscompliance findings. However, the Licenses Findings table only displays findings detected during periodic scans. In contrast, the comprehensive **Findings** table includes all license miscompliance findings regardless of their detection source, such as periodic, pull request (PR), and continuous integration (CI) scans.

#### How to access license miscompliance findings

To access license miscompliance findings, under **Modules**, select **Application Security** → **Issues** → **Licenses** → **click the Findings tab**.

### What a finding is, and why the count differs from the issue count

A finding is a detection. An issue is a decision. The license scanner emits a finding for every package-and-license pair that matches a detection rule, with no reference to policy. Cortex Cloud then evaluates each finding against the active Unified Application Security Policies, and only findings that match a policy carrying a **Create Issue** action become issues.

Two consequences follow, and both explain why the **Findings** tab is not a duplicate of the **Issues** tab:

**A finding count higher than the issue count is normal, not a defect.** Findings that match no policy remain visible on the **Findings** tab permanently and never appear on the **Issues** tab.

**One package can produce several findings.** The scanner fans out in two independent dimensions, so the finding count is not a package count:

| Fan-out dimension | Behavior                                                                                            | Source                                   |
| ----------------- | --------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| **License**       | A package declaring several licenses is evaluated once per license                                  | `licensesService.ts:54`                  |
| **Rule**          | A single license matching more than one detection rule produces one finding per matched rule        | `licensesService.ts:56`                  |
| **Root package**  | A transitive dependency reached through several root packages produces one finding per root package | `licenseFindingsReportGeneratorV2.ts:33` |

> **Note:** The rule fan-out is a filter, not a first match. `getViolatedDetectionRules()` returns every detection rule whose license list contains the detected license, and the scanner emits a finding for each. A license appearing in two rule definitions therefore produces two findings for the same package.

```mermaid
flowchart LR
    A[Package asset with declared licenses] --> B[Match each license against the five detection rules]
    B --> C[Emit one finding per license and rule match]
    C --> D[Findings tab shows every finding]
    C --> E[Policy evaluation]
    E --> F[Issues tab shows only findings that matched a Create Issue policy]
```

### The five license detection rules

The license scanner ships five detection rules. The five rules split into two families that behave differently, and the distinction determines how you interpret a finding.

**Category rules match a license against an explicit list.** Rules BC\_LIC\_3, BC\_LIC\_4, and BC\_LIC\_5 each carry a fixed list of SPDX identifiers. A finding from a category rule states that the license is a named member of that category.

**Attribute rules test a property of the license.** Rules BC\_LIC\_1 and BC\_LIC\_2 test whether the license is OSI-approved and whether the license is SPDX-recognized. A finding from an attribute rule states that something is absent — recognition or approval — rather than that the license belongs to a known category.

| Rule           | Finding type name                     | Severity | What the rule detects                                                                                                                                              |
| -------------- | ------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **BC\_LIC\_1** | Not assigned                          | Medium   | The package license is not OSI-approved. Membership is tested against the approved-OSI set loaded at `licensesService.ts:23`                                       |
| **BC\_LIC\_2** | Not assigned                          | Low      | The package license is unknown or not SPDX-recognized                                                                                                              |
| **BC\_LIC\_3** | Weak copyleft license found in code   | Medium   | The license permits combining code with other licenses, including proprietary licenses, without requiring the entire derivative work to adopt the copyleft license |
| **BC\_LIC\_4** | Strong copyleft license found in code | High     | The license requires derivative works to be distributed under the same copyleft terms as the original work                                                         |
| **BC\_LIC\_5** | Non permissive license found in code  | High     | The license imposes strict conditions on use, modification, and distribution                                                                                       |

Rule definitions, severities, and finding type names are read from `licenses.yaml`.

> **Note:** Every license finding carries the identical remediation string, `Please contact the legal team for further investigation.`, set as a constant at `licenseFindingsReportGenerator.ts:46`. The remediation field carries no per-license guidance, which is a deliberate consequence of license remediation requiring a legal determination rather than a code change.

For the complete SPDX identifier list belonging to each category rule, refer to Reference A: License categories and SPDX identifiers.

### Audit scanner coverage and policy gaps

Use the **Findings** tab when the question concerns the scanner or the policy set rather than an individual dependency. Four audit workflows justify opening the **Findings** tab instead of the **Issues** tab.

**Verify license scanner coverage.** A repository with SCA scanning enabled and zero license findings is a coverage signal, not a clean result. Filter findings by repository and confirm that each repository containing a supported dependency manifest returns findings.

**Identify policy gaps.** Compare the finding population against the issue population. A large detection population producing few issues indicates that active policies do not cover the license categories being detected. Resolve a policy gap by extending a Unified Application Security Policy to the **License Miscompliance** finding type, not by suppressing findings. For policy configuration, refer to Unified Application Security Policies.

**Review suppressed findings.** A finding suppressed by an inline comment remains on the **Findings** tab and carries both the suppression marker and the author-supplied justification. Suppression hides the finding from the issue backlog; suppression does not delete the detection record. Reviewing suppressed findings periodically is the only way to audit whether developer-applied suppressions remain justified.

**Validate detection rules.** Confirm that a known license in a known package produces a finding under the expected rule. A missing finding for a license that appears in a rule definition indicates a license-string normalization problem in the manifest parser rather than a rule problem.

> **Caution:** Do not treat the **Findings** tab as a work queue. A finding is not assignable, carries no SLA, and has no resolution status. Perform remediation on the **Issues** tab, where the policy-evaluated work items live.

**Expanded Findings details**

Clicking on a finding in the inventory table opens the **Findings** side card, which provides additional details about the finding.

* **Finding summary**: Found at the top of the card. Includes the finding name, ID and type (**Code** for license miscompliance findings)
* **Description**: A description of the finding including its location
* **Timestamp**: When the finding was last updated
* **Asset details**: Includes **Asset** (The impacted asset. Clicking on the asset opens the asset side card without needing to navigate away to the asset section) and **Asset Type** (The specific asset type in which the license miscompliance was identified)
* **Evidence**: Provides evidence and contextual details within your SDLC containing the license miscompliance finding:
  * **Finding source**
    * **Data Source:** The system or integration from which the finding data was originally pulled (such as GitHub or a CI/CD pipeline). Click the icon next to the data source to navigate to the data source itself
    * **Collaborator**: The individual or team responsible for contributing to the code or configuration where the finding was identified
  * **License information**
    * **License**. The license (MPL-2.0) including the miscompliance
    * **License Category**. The category assigned to the license. Refer to Open-source software license categories for more information about license categories
    * **OSI Approved**. Whether the license is OSI approved or not
  * **Code context**
    * **Repository:** The name of the version control repository where the finding was located
    * **Package Manager**: The tool (such as PIP) that manages the dependency in which the license miscompliance was detected
    * **Branch:** The specific branch within the repository containing the finding
    * **File Path:** The exact location of the finding within the repository file structure
    * **First Hash:** The commit hash of the first commit where this specific finding was introduced or detected
  * **Scan metadata**
    * **Run ID:** The unique identifier of the specific scan execution during which this finding was detected

### License categories and SPDX identifiers

See [Open-source software license categories](open-source-software-license-categories) for the category definitions and SPDX identifier lists.
