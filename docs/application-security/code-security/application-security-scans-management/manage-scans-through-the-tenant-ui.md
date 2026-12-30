# Manage scans through the tenant (UI)

Path: Cortex Cloud Application Security > Code Security > Manage Application Security scans > Manage scans through the tenant (UI)
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/application-security-scans-management/manage-scans-through-the-tenant-ui
Products: cortex-cloud, appsec
Summary: Track scan health, configure scanners, and resolve issues in the console.
The Cortex Cloud console provides a centralized, visual interface to track scan health, configure scanners, and resolve detected issues across your repositories and pipelines.

## How to access scan management

1. Under **Modules**, select **Application Security**.
2.  Under **Scans**, select a scan type:

    * **Branch Periodic scanning**: Scans code branches on a schedule to identify vulnerabilities early in development. For more information about branch periodic scans, refer to [Branch periodic scans](manage-scans-through-the-tenant-ui/branch-periodic-scans.md)
    * **Pull Request scans**: Scans code changes within pull requests to prevent the introduction of new vulnerabilities. For more information about pull request scans, refer to [Pull Request scans](manage-scans-through-the-tenant-ui/pull-request-scans.md)
    * **CI scans**: Detects exposed secrets, misconfigurations, package vulnerabilities, and license non-compliance in your continuous integration pipelines. For more information, refer to [CI scans](manage-scans-through-the-tenant-ui/ci-scans.md)

    Which scanners run on each repository, and whether pull requests are scanned, is set on Global Scan Configuration and in each repository's Scan Configuration. See application-settings.

## Scan data presentation

Every periodic, pull request, and CI scan reports scan health: whether each enabled scanner completed, which scanner failed, and the error code for each failure. See scan-health. Pull request and CI scans also report a scan status, the policy verdict.

Periodic, pull request and CI scan details are presented on the Cortex Cloud console across two levels of granularity: an inventory table providing a list of scans, and a side panel providing general scan details including a high-level breakdown of the findings and issues detected during the scan, and an expanded description card, providing detailed information about the issues generated from these scans.

> **Note:** ### Note
>
> **Note:** While scans provide a comprehensive inventory of all issues detected during a scan, dedicated inventories are also maintained for specific scan types for more granular management. For more information, refer to [Code Security scanners](../code-security-scanners.md).
