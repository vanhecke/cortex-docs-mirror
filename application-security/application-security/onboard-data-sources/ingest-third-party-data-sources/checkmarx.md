---
description: Ingest Checkmarx One SAST and SCA results alongside native findings.
tags:
  - cortex-cloud
  - appsec
---

# Checkmarx

The Checkmarx integration automatically ingests Checkmarx One scan results into Cortex Cloud, normalizing and displaying them alongside native security findings. The integration supports both **Static Application Security Testing (SAST)** CWE-classified code weakness findings and **Software Composition Analysis (SCA)** CVE vulnerabilities and license miscompliance findings.

Each ingested finding is tagged with the originating data source so the finding can be filtered and traced back to Checkmarx.

## **Multi-channel workflows**

The integration is managed across three channels: the Tenant (UI), the public REST API, and the Terraform provider. Ingested findings surface exclusively in the Tenant (UI).

For more information about workflow selection, see [third-party-integrations-lifecycle-administration-and-automation](third-party-integrations-lifecycle-administration-and-automation "mention").

## Prerequisites

Before configuring the Checkmarx integration, verify the following:

| Prerequisite                               | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Cortex Cloud license**                   | A base Cortex Cloud license with the Application Security add-on                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Cortex Cloud user permissions**          | <p><strong>View/Edit</strong> permissions for <strong>Data Sources and Integrations</strong>.</p><p><strong>RBAC</strong> role: <strong>AppSec Admin</strong></p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Connected version control system (VCS)** | A connected VCS (such as GitHub) and at least one onboarded repository                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Checkmarx One tenant**                   | An active Checkmarx One tenant with at least one project configured and scanned (SAST, SCA, or both, depending on which finding categories are to be ingested)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Checkmarx One credentials**              | <p>The Checkmarx integration accepts either of these credential modes:</p><ul><li><strong>OAuth Client</strong> (default): <strong>Client ID</strong> and <strong>Client Secret</strong> issued by Checkmarx One. This is the recommended production option when the administrator can create an OAuth client scoped to the tenant</li><li><strong>API Key</strong>: A Checkmarx One API key generated in the IAM portal. Use this when OAuth client credentials are not available</li></ul>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **Checkmarx One permissions**              | <p>Both credential modes require the <code>ast-viewer</code> capability to read projects and scan results.</p><ul><li><p><strong>OAuth Client</strong></p><ul><li><strong>Role assignment:</strong> Manually map the <code>ast-viewer</code> and <code>default-roles</code> roles directly to the OAuth Client</li><li><strong>Scope assignment:</strong> Manually add the OAuth Client to the target <strong>Group</strong>, <strong>Team</strong>, or <strong>Tenant</strong> scope in <strong>Access Management</strong>. Otherwise, the API returns an empty list</li></ul></li><li><p><strong>API Key</strong></p><ul><li><strong>Role assignment:</strong> No roles are assigned to the key. The generating user account must hold the <code>ast-viewer</code> role</li><li><strong>Scope assignment:</strong> The key inherits the generating user's <strong>Group</strong> and <strong>Team</strong> access</li><li><strong>Best practice:</strong> Generate the API key with a restricted service account, not an admin account</li></ul></li></ul> |
| **Checkmarx One tenant URL**               | The Checkmarx One regional base URL for the tenant. See the supported regions below                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |

### Supported Checkmarx One regions

Use the hostname that matches your Checkmarx One tenant region.

| Region (UI label)    | Hostname                 |
| -------------------- | ------------------------ |
| US                   | `ast.checkmarx.net`      |
| US 2                 | `us.ast.checkmarx.net`   |
| Germany              | `deu.ast.checkmarx.net`  |
| Europe               | `eu.ast.checkmarx.net`   |
| Europe 2             | `eu-2.ast.checkmarx.net` |
| Australia            | `anz.ast.checkmarx.net`  |
| India                | `ind.ast.checkmarx.net`  |
| Singapore            | `sng.ast.checkmarx.net`  |
| United Arab Emirates | `uae.ast.checkmarx.net`  |

## Manage integration instances

Manage administration channels, credential rotation, and integration deletion in [third-party-integrations-lifecycle-administration-and-automation](third-party-integrations-lifecycle-administration-and-automation "mention").

## Manage ingested findings

Investigate findings, prioritize issues, remediate risks, and enforce policies in [manage-the-third-party-data-lifecycle](../../../application-security-posture-management-aspm/manage-the-third-party-data-lifecycle "mention").

## Next step

* [tenant-ui-workflow](checkmarx/tenant-ui-workflow "mention")

### Learn more

* [troubleshooting](checkmarx/troubleshooting "mention")
* [frequently-asked-questions](checkmarx/frequently-asked-questions "mention")
