---
description: Find and resolve security findings in Visual Studio, step by step.
tags:
  - cortex-cloud
  - appsec
---

# Workflow

The 5-stage developer workflow defines the end-to-end lifecycle for identifying and resolving security findings directly within Visual Studio. Use the summary table below as a quick-reference map, or jump to the subsequent sections for detailed step-by-step instructions, edge cases, and remediation syntax.

| Stage          | Goal / action                                                           | Primary surface                                   |
| -------------- | ----------------------------------------------------------------------- | ------------------------------------------------- |
| 1. Scan        | Trigger a solution-wide baseline or focused edit scan                   | Home view (Run full scan) or scan on save         |
| 2. Understand  | Review issue counts across security risk categories                     | Findings view (category tree)                     |
| 3. Prioritize  | Filter work queue by risk tier and fix availability                     | Filter bar (category chips, Has Fix, severity)    |
| 4. Investigate | Inspect affected line, risk context, and scanner details                | Code editor and issue view (selecting a finding)  |
| 5. Remediate   | Apply automated fix, rotate credential, upgrade dependency, or suppress | Issue view actions (Fix, Suppress, documentation) |

### Scan, triage, and remediation steps

#### Execute scans

* **Full solution scan**: Select **Run full scan** on the Home view. Use this when establishing a baseline at session startup or after major merges and dependency updates
* **Scan on save**: Saving any file triggers an automatic batch scan (collecting all files saved within a 5-second window). Saving manifest files (such as package.json, Pipfile, go.mod) automatically scans accompanying lockfiles. Scan on save is enabled by default; to turn it off, clear Scan on save under **Tools > Options > Cortex Cloud > General**

#### Prioritize issues

The Issues tree organizes results by category (IAC, SECRETS, SCA, LICENSES, OSS, MALICIOUS\_PACKAGES), folder, and file location.

* **Filter bar controls**:
  * **Category chips**: Toggle visibility for individual risk classes
  * **Has Fix**: Narrows the tree to IaC findings with automated code patches and SCA vulnerabilities with command fixes
  * **Severity toggle**: Sorts findings between highest-severity (default) and lowest-severity
* **Sequencing queue**: Remediate MALICIOUS\_PACKAGES and SECRETS immediately due to active compromise risks, then address remaining findings by Severity
* **Static severity vs. platform urgency**: Severity in the IDE is a static classification. When code is pushed to Cortex Cloud (PR/CI), the platform evaluates Urgency by integrating code-to-cloud deployment context, asset criticality, and threat intelligence

#### Investigate issues

Select any finding in the tree to open the affected file at the precise line and render the Issue View.

* **In-editor experience**: Affected code lines feature translucent red highlighting. Hovering over the highlight reveals finding details and severity.
* **Secret validation labels**:
  * **Privileged secret**: Active credential with elevated administrative permissions. Rotate immediately
  * **Valid secret**: Confirmed active credential. Revoke and rotate immediately
  * **Invalid secret**: Inactive credential. Remove from code and verify revocation
* **Raw finding data**: Right-click a tree finding and choose Show Result JSON or Show Original Scanner JSON to view raw CLI output

#### Remediation paths

| Finding type                    | Primary remediation path                                                                               |
| ------------------------------- | ------------------------------------------------------------------------------------------------------ |
| IaC misconfiguration            | Select Fix to automatically apply recommended code replacement and save the file                       |
| SCA vulnerability               | Upgrade the direct or transitive dependency to the specified Fixed Version or Root Package Fix Version |
| Secrets                         | Revoke and rotate the credential at the provider, then remove the hardcoded secret from source control |
| Licenses and malicious packages | Replace noncompliant/malicious packages immediately (Suppression is disabled for these categories)     |

#### Suppress findings

If a finding is an accepted risk, select **Suppress** in the **Finding View**, enter a mandatory justification, and click OK. The extension inserts a scoped suppression comment and removes the finding.

* **Language suppression formats**:
* C#, C, C++, Java, Go, JS, TS, Bicep: `//` `cortex:skip=<RULE_ID>: <justification>`
* XML, .csproj, HTML: `<!-- cortex:skip=<RULE_ID>: <justification> -->`
* Terraform, Dockerfile, Ansible, YAML: `# cortex:skip=<RULE_ID>: <justification>`
* Kubernetes / Helm: Annotation under metadata.annotations: `cortex.io/skip<N>: <RULE_ID>=<justification>`
* JSON package manifests: Entry in `"//" array: "cortex:skip=<CVE_ID>: <justification>"`

### Extension actions and special capabilities

#### Scan history tracking

The History view maintains records for the 20 most recent full scans and 20 most recent scan-on-save runs per solution.

* **CLI command extraction**: Provides options to `Run in terminal`, `Run with debug logs,` or `Copy command to clipboard`
* **Security precaution**: Recorded CLI execution strings contain `--api-key` and `--api-key-id` in plain text. Redact credentials before sharing terminal logs

#### Model Context Protocol (MCP) server scanning

To mitigate AI-assisted development security risks, the extension automatically discovers local MCP server configurations on the developer workstation and uploads posture details to Cortex Cloud.

* Runs in the background once per Visual Studio startup when connected
* Enabled by default. To turn it off, clear Enable MCP Scanning under **Tools > Options > Cortex Cloud > General**. Changes take effect the next time Visual Studio starts
