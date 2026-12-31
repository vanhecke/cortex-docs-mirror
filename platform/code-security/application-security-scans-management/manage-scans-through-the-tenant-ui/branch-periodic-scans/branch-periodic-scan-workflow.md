# Branch periodic scan workflow
> Configure, assess, triage, and investigate branch periodic scans.
Applies to: APPSEC
src: application-security/code-security/application-security-scans-management/manage-scans-through-the-tenant-ui/branch-periodic-scans/branch-periodic-scan-workflow

The workflow proceeds from prevention through assurance to investigation and recovery. Configure coverage first — a scan that was never configured to run cannot be triaged.

```mermaid
flowchart TD
    A[Configure repository scan coverage] --> B[Periodic scan runs every 12 hours]
    B --> C{Scan health?}
    C -->|Completed| D[Investigate scan results by issue category]
    C -->|Partially or Error| E[Triage the failed scan]
    D --> F[Prioritize and remediate each issue]
    F --> G[Verify on the next cycle]
    E --> H[Diagnose the cause in data source instance health]
    H --> I[Correct the cause, then rescan]
    I --> B
```

## Workflow procedure

1. [configure-repository-scan-coverage](branch-periodic-scan-workflow/configure-repository-scan-coverage.md).
2. [assess-scan-coverage-and-health-across-the-portfolio](branch-periodic-scan-workflow/assess-scan-coverage-and-health-across-the-portfolio.md).
3. [investigate-a-scan-result-prioritize-the-issues-and-remediate](branch-periodic-scan-workflow/investigate-a-scan-result-prioritize-the-issues-and-remediate.md).
4. [triage-a-scan-that-failed-or-completed-partially](branch-periodic-scan-workflow/triage-a-scan-that-failed-or-completed-partially.md).
5. [diagnose-a-scan-failure-through-data-source-instance-health](branch-periodic-scan-workflow/diagnose-a-scan-failure-through-data-source-instance-health.md).
