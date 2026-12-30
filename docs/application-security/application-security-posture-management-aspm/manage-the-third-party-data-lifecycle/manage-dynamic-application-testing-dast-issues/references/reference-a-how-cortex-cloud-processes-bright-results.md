# Reference A: How Cortex Cloud processes Bright results

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Manage the third-party data lifecycle > Manage dynamic application testing (DAST) issues > References > Reference A: How Cortex Cloud processes Bright results
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/manage-the-third-party-data-lifecycle/manage-dynamic-application-testing-dast-issues/references/reference-a-how-cortex-cloud-processes-bright-results
Products: cortex-cloud, appsec
Summary: How Cortex Cloud keeps findings in sync with the latest Bright scan of each project.
1. Bright scans your applications according to the scans defined in Bright.
2. Cortex Cloud authenticates to Bright with an API token and, during each periodic scan, ingests the latest scan results for each mapped Bright project.
3. Cortex Cloud creates one DAST finding for each open Bright result.
4. Cortex Cloud builds an OpenAPI specification from the entry points that Bright discovered in each project, and adds each entry point to the inventory as an API endpoint asset. Each DAST finding is attached to its matching endpoint. See reference-d-api-endpoint-inventory-built-from-bright-data.
5. During periodic scans, policies that use the Dynamic application testing finding type evaluate the findings. Each finding that matches a policy becomes a DAST issue.

Ingestion reflects the latest Bright scan of each project. When a newer scan no longer contains a result, the corresponding finding is removed from Cortex Cloud.
