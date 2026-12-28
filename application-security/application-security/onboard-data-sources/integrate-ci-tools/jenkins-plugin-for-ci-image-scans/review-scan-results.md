---
description: Review scan results on the Jenkins build page and in the Cortex Cloud console.
tags:
  - cortex-cloud
  - appsec
---

# Review scan results

Every scan run by the Cortex Cloud plugin for Jenkins produces output across two primary destinations: locally on the Jenkins build page for immediate build gating diagnosis, and centrally in the Cortex Cloud console for security triage and audit reporting.

| **Destination**      | **What the destination reports**                                                                                                                    | **Use when**                                                                                           |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Jenkins build page   | The verdict for a single build: target image, pass/fail status, CLI exit code, severity breakdown, and detailed vulnerability and compliance tables | Diagnosing why a specific build passed or failed and reviewing local gating decisions                  |
| Cortex Cloud console | The scan record under **CI/CD scans** (correlated by job name and build number) and individual image findings under **Cloud Workload Protection**   | Triaging vulnerabilities, secrets, and malware across pipelines and performing centralized remediation |

A Jenkins-originated scan runs the Cortex Unified CLI image scan command, sending results to the tenant exactly as a scan executed from a terminal would.

### Review results on the build page

Each build that executes a scan displays a summary line on the main build page—showing the status, image target, vulnerability count, compliance count, and a per-severity breakdown when vulnerabilities exist—and adds a **Cortex Cloud Scan** entry to the left navigation.

#### Accessing the build scan report:

1. Open the build.
2. Select **Cortex Cloud Scan** from the left navigation menu.

#### Build page report elements

The **Cortex Cloud Scan** page details the complete scan output and gating results:

| **Element**            | **Content**     | **Details and behavior**                                                                                                                                                       |
| ---------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Target**             | Image reference | Displays the scanned image reference (for example, `myrepo/app:1.2.3`). Links from the main build page summary line to this detailed report                                    |
| **Status**             | Build verdict   | Reports `PASSED`, or the specific failure status when a gate fires                                                                                                             |
| **CLI exit code**      | Integer code    | The raw exit code returned by the Cortex Unified CLI                                                                                                                           |
| **Console**            | Deep link       | Displays a **View in Cortex** link directly to the scan record in the Cortex Cloud console when returned by the tenant                                                         |
| **Severity breakdown** | Finding counts  | Displays counts for Critical, High, Medium, and Low. (Generated when at least one vulnerability is reported; for compliance-only scans, review counts in the compliance table) |
| **Vulnerabilities**    | Sortable table  | Displays CVE (linked to advisory), Severity, CVSS, Package, Version, and Status                                                                                                |
| **Compliance issues**  | Sortable table  | Displays Title, Severity, and Description covering malware and leaked secret findings                                                                                          |

> **Note on unparseable findings:** When a scan produces no machine-readable findings, the **Cortex Cloud Scan** page reports the target, status, and exit code, while the finding tables display **No vulnerabilities reported. and No compliance issues reported**_._

**Note**: To understand the exact logic the plugin uses to evaluate these findings and decide the final build result, see [reference-f-how-the-plugin-decides-the-build-result](references/reference-f-how-the-plugin-decides-the-build-result "mention").

### Review results in the Cortex Cloud console

The plugin automatically attaches the originating Jenkins job name (as the CI pipeline identifier) and the Jenkins build number (as the CI build identifier) to every scan, correlating console scan records directly to Jenkins builds without requiring manual job configuration.\
See [Reference C: Arguments the plugin sends automatically](https://docs.google.com/document/d/14g7gxNQBesTCeHNVj7sfPgd4QU3AeMJIZ66sa7Q8aJk/edit#reference-c-arguments-the-plugin-sends-automatically).

#### Console access and permissions

* **Console View Permission:** Viewing Jenkins scan results in the Cortex Cloud console requires the `Application Security CI CD View` user permission on the console account. (This permission governs user console visibility only and is separate from the API key permissions used by the plugin)
* **Deep Link Navigation:** When the tenant returns a deep link, selecting **View in Cortex** from the build page's **Console** row opens the scan directly in the Cortex Cloud console

#### Console access and permissions

* **Console View Permission:** Viewing Jenkins scan results in the Cortex Cloud console requires the `app_sec_scans_ci_cd_view` user permission on the console account. (This permission governs user console visibility only and is separate from the API key permissions used by the plugin).
* **Deep Link Navigation:** When the tenant returns a deep link, selecting **View in Cortex** from the build page's **Console** row opens the scan directly in the Cortex Cloud console.

IMPORTAN&#x54;**:** To ensure scans register in the console, the API key configured in Jenkins must carry **write permission**. If the API key lacks write permission or if **Upload mode** is set to restrict uploads, the scan silently falls back to no-upload mode. Under no-upload mode, local build gates still evaluate and report on the Jenkins build page, but the Cortex Cloud console records no scan, and findings will not reach Cloud Workload Protection.

#### Investigate and remediate findings in Cloud Workload Protection

Because Jenkins image scans execute using the Cortex Unified CLI, all uploaded vulnerabilities, secrets, and malware findings land under **Cloud Workload Protection**. Security teams can investigate, prioritize, and remediate these findings alongside container scans from all other environment sources.

\
<br>
