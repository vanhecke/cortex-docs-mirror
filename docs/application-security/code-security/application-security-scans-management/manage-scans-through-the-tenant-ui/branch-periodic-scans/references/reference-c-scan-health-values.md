# Reference C: Scan health values

Path: Cortex Cloud Application Security > Code Security > Manage Application Security scans > Manage scans through the tenant (UI) > Branch periodic scans > References > Reference C: Scan health values
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/application-security-scans-management/manage-scans-through-the-tenant-ui/branch-periodic-scans/references/reference-c-scan-health-values
Products: cortex-cloud, appsec
Summary: Scan health values and what each one means.
Scan health indicates whether all scanners completed execution during a scan. Scan health applies to branch periodic scans, CI scans, and pull request scans. For the status of each scanner and SCA sub-scanner, and for scan error codes, see scan-health.

| Scan health | Probable cause | Coverage consequence | Next action |
| --- | --- | --- | --- |
| **Completed** | Every scanner completed execution. | Results are complete for every enabled scanner. A zero count for a scanner category is a genuine clean result for that category | Investigate the issues produced by the scan. Confirm that the enabled scanner set matches the intended coverage for the repository |
| **Partial** | One or more scanners failed or were skipped while others succeeded — for example, the IaC scanner succeeded and the Secrets scanner failed. | Results are absent, not clean, for each scanner that **Scanner Health** reports as «FAILED» or «PARTIAL». Results from scanners that **Scanner Health** reports as **Completed** are usable | Diagnose the cause in the data source instance health view, correct the cause, then rescan. Do not treat any category count from this scan as a clean result |
| **Failed** | The scan failed to complete. Common causes are a revoked or expired token, missing repository permissions, a clone failure, or a connection failure to the VCS provider. | No results are available for the repository for this cycle. The repository is unassessed | Diagnose the cause in the data source instance health view, correct the cause, then rescan |
| **In Progress** | The scan is currently executing. | Results are not yet final and are subject to change when the scan completes | Take no action. The **Rescan** action is not available while a scan is in progress |

> **Note:** The **Rescan** action is available only for a branch periodic scan with a scan health of «FAILED» or «PARTIAL», and requires the `app_sec_scans_periodic_edit` permission.
