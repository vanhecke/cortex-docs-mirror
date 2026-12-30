# Additional References

Path: Cortex XSIAM APIs > Issues APIs > Additional References
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/issues-apis/issues-papi-tables
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/issues-apis/issues-papi-tables
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam

## Supported Filter Fields & Values [](#supported-filter-fields-values)

Used by the Retrieve Issues based on filters endpoint to define the supported fields, operators, and values for the `filters` parameter.

| Field | Operator | Value Type | Example / Allowed Values |
| --- | --- | --- | --- |
| `id` | `in` | Array of integers | `[123, 456, 789]` |
| `external_id` | `in` | Array of strings | `["abc-12345-def", "ext-67890"]` |
| `detection.method` | `in` | Array of strings | `["XDR Agent", "XDR Analytics", "PAN NGFW", "XDR BIOC", "XDR IOC", "Threat Intelligence", "Correlation", "Prisma Cloud", "Prisma Cloud Compute", "ASM", "IoT Security", "Custom Issue", "Health", "Attack Path", "Posture Policy", "CSPM Scanner", "CAS CVE Scanner", "CAS Drift Scanner", "IaC Scanner", "CAS Secret Scanner", "CI/CD Risks", "CLI Scanner", "CIEM Scanner", "Agentless Disk Scanner", "Kubernetes Scanner", "Compute Policy", "Secrets Scanner", "SAST Scanner", "Data Policy", "Vulnerability Policy", "AI Security Posture", "DLP", "Graph Engine", "API Traffic Monitor", "API Posture Scanner"]` |
| `issue_domain` | `in` | Array of strings | Default domains: `["Security", "Health", "Hunting", "IT", "Posture"]`. Custom domains may also be configured per tenant. |
| `severity` | `in` | Array of strings | Allowed: `["INFO", "LOW", "MEDIUM", "HIGH", "CRITICAL"]` |
| `_insert_time` | `gte`, `lte` | Integer (epoch ms) | `1700000000000` |
| `last_modified` | `gte`, `lte` | Integer (epoch ms) | `1700000000000` |
| `observation_time` | `gte`, `lte` | Integer (epoch ms) | `1700000000000` |
| `status.progress` | `in` | Array of strings | Allowed: `["New", "In Progress", "Resolved"]` |
| `assigned_to` | `in` | Array of strings | Email addresses, e.g. `["alice@example.com"]` |
| `assigned_to_pretty` | `in` | Array of strings | Display names, e.g. `["Alice Smith"]` |
| `asset_group_names` | `in` | Array of strings | Group names, e.g. `["Production Servers", "PCI Scope"]`. Not case sensitive. Unknown names match nothing. |
| `xdm.resolution_sla` | `gt`, `lt` | String (duration) | `"1d 23h 1m"` |
| `xdm.resolution_timer` | `gt`, `lt` | String (duration) | `"1d 23h 1m"` |


## Parts

- [Part 2](issues-papi-tables--02-supported-fields-for-issue-exception-filters.md)
- [Part 3](issues-papi-tables--03-file-xdm-file-xdm.md)
