# Branch periodic scan workflow

Path: Cortex Cloud Application Security > Code Security > Manage Application Security scans > Manage scans through the tenant (UI) > Branch periodic scans > Branch periodic scan workflow
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/application-security-scans-management/manage-scans-through-the-tenant-ui/branch-periodic-scans/branch-periodic-scan-workflow
Products: cortex-cloud, appsec
Summary: Configure, assess, triage, and investigate branch periodic scans.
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

1. configure-repository-scan-coverage.
2. assess-scan-coverage-and-health-across-the-portfolio.
3. investigate-a-scan-result-prioritize-the-issues-and-remediate.
4. triage-a-scan-that-failed-or-completed-partially.
5. diagnose-a-scan-failure-through-data-source-instance-health.
