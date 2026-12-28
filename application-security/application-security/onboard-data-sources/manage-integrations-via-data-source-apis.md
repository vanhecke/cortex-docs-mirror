---
description: Manage VCS, CI/CD, and third-party integrations through the Data Source APIs.
tags:
  - cortex-cloud
  - appsec
---

# Manage integrations via data source APIs

The Cortex Cloud Application Security Data Source APIs provide programmatic lifecycle management for existing integrations such as version control platforms, CI/CD pipelines, and third-party security tools.

These APIs automate day-to-day governance by allowing you to programmatically list, inspect, update, and delete integrations to audit coverage, modify repository scopes, monitor health, and decommission retired tools. You can also create collector data sources.

**Scope:** The create operation supports the `COLLECTOR` data source type only. Onboard other data source types in the Cortex Cloud console. These APIs do not execute security scans or enforce prevention policies, which are handled natively by the platform once a source is connected.

## Prerequisites

Before calling the data sources APIs, verify the following requirements:

* **API key pair:** Generate an API key (Key ID + Key Secret) from **Settings** → **Configurations** → **API Keys** in the Cortex Cloud tenant. The API key must have sufficient permissions to manage integrations
* **Authentication headers:** All requests require the `x-xdr-auth-id` header (Key ID) and the `Authorization` header (Key Secret). Refer to the Cortex Cloud Platform APIs documentation for the exact authentication format
* **Base URL:** `https://api-<your FQDN>`, where `<your FQDN>` is your tenant's fully qualified domain name. The data sources API path is `/public_api/appsec/v1/data_source_instances`
* **RBAC permissions:** The API key must be associated with a role that grants read access to list and inspect integrations, and write access to create, update, or delete integrations in the ASPM module
* **License:** A Cortex Cloud Runtime Security or Cortex Cloud Posture Management base license with the Application Security add-on is required

## Data source categories

AppSec data source integrations span version control systems, CI/CD systems, the Cortex CLI, and third-party vendors. Use the `type` and `type_category` query parameters to filter integrations when you list them, for example in coverage audit scripts.

| Integration group           | `type` values                                                                                                                          |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Version Control Systems** | `github`, `github-enterprise`, `gitlab`, `gitlab-self-managed`, `bitbucket`, `bitbucket-datacenter`, `azure-repos`, `aws-code-commit`  |
| **CI/CD Systems**           | `github-actions`, `jenkins`, `jenkins-server`, `circle-ci`, `circle-ci-cd`, `aws-code-build`, `hcp-tfc-run-tasks`, `hcp-tfe-run-tasks` |
| **Cortex CLI**              | `cortex-cli`                                                                                                                           |
| **Third-Party Vendors**     | `semgrep`, `sonar-qube`, `veracode`, `snyk`, `jfrog`                                                                                   |
| **Generic Collectors**      | `collector`                                                                                                                            |

### Type category filtering

When listing data sources through the API, use the `type_category` query parameter to scope the response. Supported values:

* `vcs-integrations`
* `ci-cd-scanning-integrations`
* `cli-integrations`
* `external-vendor-integrations`

## Supported API operations

The data sources public API exposes the following endpoints under the base path `/public_api/appsec/v1/data_source_instances`. SAST findings are uploaded through the collector endpoint under `/public_api/appsec/v1/collectors`.

| Operation             | Method   | Endpoint                                           | Description                                                                                                                                                    |
| --------------------- | -------- | -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| List data sources     | `GET`    | `/public_api/appsec/v1/data_source_instances`      | List all AppSec data source integrations. Filter by `type` (specific integration type) or `type_category` (integration category)                               |
| Get data source by ID | `GET`    | `/public_api/appsec/v1/data_source_instances/{id}` | Retrieve the full details of a specific data source integration by its unique identifier                                                                       |
| Create data source    | `POST`   | `/public_api/appsec/v1/data_source_instances`      | Create a new data source instance. The request body `type` supports `COLLECTOR` only                                                                           |
| Update data source    | `PUT`    | `/public_api/appsec/v1/data_source_instances/{id}` | Update the selection type (`selectionType`), selected repositories (`state`), external projects (`externalProjects`), or unique properties of a data source    |
| Delete data source    | `DELETE` | `/public_api/appsec/v1/data_source_instances/{id}` | Delete the specified data source instance                                                                                                                      |
| Upload SAST findings  | `POST`   | `/public_api/appsec/v1/collectors/{collectorId}`   | Upload SAST findings from third-party security tools to Cortex Cloud Application Security using the Collector API. Accepts scan results in SARIF v2.1.0 format |

For the complete API reference, including request and response schemas, query parameter documentation, and error codes, refer to [Data Sources](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/data-sources).
