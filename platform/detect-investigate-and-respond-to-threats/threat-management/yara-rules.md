# YARA rules
Applies to: XSIAM CLOUD-RT
src: cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/yara-rules, cortex-cloud-runtime-security/threat-management/detection-rules/what-are-detection-rules/yara-rules

## What is YARA rules scanning?

YARA is an open-source pattern-matching language that security teams use to identify and classify files. A YARA rule describes what a file of interest looks like. Each rule has a name and three main sections:

* **meta**: Descriptive information about the rule, such as the author, a description, and references. It does not affect matching.
* **strings**: Patterns to look for; text strings, hexadecimal byte sequences, or regular expressions.
* **condition**: Logic that decides whether a file matches, for example, all strings are present and the file starts with the `MZ` header.

YARA File Scanning runs custom YARA rules against files on Windows endpoint disks. Import your YARA rules into Cortex, select the rules and target endpoints, and optionally include or exclude paths. The Cortex XDR agent scans the file system on each target endpoint. Each file that matches a rule is listed in the **Action Center** and is recorded as an event in the `xdr_yara_scan_data` dataset.

Common uses include:

[only XSIAM]

* Scoping an incident: Search endpoints for files that match known malware or indicators of compromise (IOCs) to identify affected endpoints.
* Finding dormant threats: Find malicious files stored on disk that have not run, then respond before they execute.
* Responding to new threat intelligence: Run rules published for a new threat to check whether it exists in your environment.

[/only]

[only CLOUD-RT]

* Scoping an incident: Search endpoints for files that match known malware or indicators of compromise (IOCs) to identify affected endpoints
* Finding dormant threats: Find malicious files stored on disk that have not run, then respond before they execute
* Responding to new threat intelligence: Run rules published for a new threat to check whether it exists in your environment

[/only]

Each match includes file details (name, paths, size, SHA-256 and MD5 hashes, and signer) and endpoint details (hostname, operating system version, IP address, agent ID, and version).

**Note:**
YARA File Scanning complements the agent's real-time malware protection. Real-time protection checks files when they are written or run. YARA File Scanning checks files stored on disk, using your rules, whenever you start a scan.

You can manage YARA rules and run scans in several ways.

[only XSIAM]

| Method | Action | Details |
|---|---|---|
| Cortex XSIAM tenant | Work interactively: Review rules, start ad-hoc scans, and investigate results. | Import and view rules on the **YARA Rules** page, start scans with the scan wizard, and review results in the **Action Center**. |
| Public application programming interface (API) | Integrate YARA File Scanning with external tools, such as a threat intelligence platform or a continuous integration (CI) pipeline that publishes rules. | Add, list, and delete rules, and start or abort scans. For more details see [YARA rules API](../../../api/yara-rules-and-scans/yara-rules.md) |
| AgentiX Endpoint Investigation Agent | Run scans, work with rules, and review results in natural language during an investigation. | Ask the agent to:

[/only]

[only CLOUD-RT]

| Method | Action | Details |
|---|---|---|
| Cortex Cloud tenant | Work interactively: Review rules, start ad-hoc scans, and investigate results. | Import and view rules on the **YARA Rules** page, start scans with the scan wizard, and review results in the **Action Center**. |
| Public application programming interface (API) | Integrate YARA File Scanning with external tools, such as a threat intelligence platform or a continuous integration (CI) pipeline that publishes rules. | Add, list, and delete rules, and start or abort scans. |
| AgentiX Endpoint Investigation Agent | Run scans, work with rules, and review results in natural language during an investigation. | Ask the agent to:

[/only]

- Run specific rules on specific endpoints.

- Explain what a rule detects.

- Validate that a rule's logic matches its intended purpose.

- Generate new YARA rules.

- Suggest optimizations to existing rules.

- Summarize scan results.

For information about correlation rules, see the [Cortex documentation](detection-rules/what-are-detection-rules/whats-a-correlation-rule.md).
|
| Playbooks | Automate scans as part of a repeatable response, for example, scan affected endpoints when an incident is created. | Use YARA commands in playbook tasks to start scans and act on the results. |
| XQL | Hunt, correlate, and report on scan results. | Query the `xdr_yara_scan_data` dataset. See Query YARA scan results with XQL. |

To scan Windows endpoints with custom YARA rules:

1. Import `.yar` files on the **YARA Rules** page.
2. Select the rules to run and the Windows endpoints to scan.
3. Optionally define include or exclude paths.
4.  Run the scan.

    The Cortex XDR agent scans files on each target endpoint disk.
5. Review results in the **Action Center**.
6. Query the `xdr_yara_scan_data` dataset with XQL.

## Prerequisites

[only XSIAM]

| Requirement | Details |
|---|---|
| Operating system | Windows |
| Cortex XDR agent | Version 9.4 or later |
| License | Cortex XSIAM Enterprise license |
| Role permissions | For full access to view, import, delete, and run scans:

[/only]

[only CLOUD-RT]

| Requirement | Details |
|---|---|
| Operating system | Windows |
| Cortex XDR agent | Version 9.4 or later |
| License | Cortex Pro per EP |
| Role permissions | For full access to view, import, delete, and run scans:

[/only]

- Instance Administrator

- Security Admin

- Privileged Responder

|

## Import YARA rules

Import YARA rules by uploading `.yar` files.

1. Navigate to **Threat Management** → **Detection Rules** → **YARA**.
2. Select **Import Rules**.
3. In the **Import Rules** dialog box, upload one or more `.yar` files.
4. Select **Import**.

The imported rules appear on the **YARA Rules** page and can be selected for scans.

## Start a YARA scan

1. Navigate to **Threat Management** → **Detection Rules** → **YARA**.
2. Select the rules to run, then select **Run this rule**.
3. Enter a scan name in the scan wizard. Use a name that is easy to recognize later, such as `Quarterly Malware Sweep`.
4.  Select the target endpoints. Use the endpoint filter to narrow the list.

    Only eligible endpoints can be scanned (Windows and agent version 9.4 or later).
5. Optionally define the scan scope by including or excluding paths.
6. Review the summary and start the scan.

[only XSIAM]

Cortex XDR sends the scan to selected endpoints. The scan action is summarized, for example as follows:

[/only]

[only CLOUD-RT]

Cortex XDR sends the scan to selected endpoints. The scan action is summarized as follows:

[/only]

> Scan "Quarterly Malware Sweep" ran 3 YARA rules on 24 endpoints (for example, `DESKTOP-PRHKT0F`), scanning `C:\Users` and `C:\ProgramData`.

## Investigate YARA scan results

Each result is available in two places:

[only XSIAM]

* **YARA Scan results:** see the Action Center for reviewing and filtering hits.
* Query YARA scan results with XQL.

[/only]

[only CLOUD-RT]

* **YARA Scan Results table:** A dedicated table in the tenant for reviewing and filtering hits
* Query YARA scan results with XQL

[/only]

### View YARA scan results

The YARA Scan Results table lists hits from your scans.

1. Navigate to **Investigation & Response** → **Response** → **Action Center**.
2. Filter the table by scan, rule, endpoint, or file hash.
3. Review file and endpoint details for each hit.

[only XSIAM]

### Query YARA scan results with XQL

[/only]

Use XQL to search, correlate, and aggregate YARA hits across your environment. Start every query with `dataset = xdr_yara_scan_data`.

## Limitations and considerations

The following apply to YARA file system scanning:

| Limit | Value |
|---|---|
| Supported operating system | Windows only |
| Scan trigger | On demand only |
| Scan type | File system only |
| Rules per tenant | 10,000 |
| Rules per scan | 1 through 500 |
| Include or exclude paths per scan | Up to 50 |
| Upload file size | 500 KB per `.yar` or `.yara` file |
| File size scanned | Files up to 250 MB |
| Concurrent scans | One YARA scan per endpoint |
| Action delivery | Expires after 48 hours |
| Action details retention | 30 days |

The agent runs YARA scans at a lower priority than most endpoint scans. Scan duration can vary on busy endpoints.

### Best practices

* Test new rules on a small endpoint group before scanning the fleet.
* Limit scans to relevant paths, such as user profiles.
* Use efficient rules with file-type and file-size checks.
* Store rules in source control and use the API to synchronize updates.
* Narrow the rule or path scope if a scan reaches its match limit.
* Investigate matches with causality data, file search, and IOC rules.
