---
description: Reference for third-party integration API operations.
tags:
  - cortex-cloud
  - appsec
---

# Reference A: Programmatic automation

Use the API workflow for automation and bulk operations across multiple tenants. The public API does not update integration credentials; rotate credentials in the console. For comprehensive request and response schemas, query parameters, and error codes, refer to [Data Sources](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/data-sources).

**Authentication:** Requests require the `x-xdr-auth-id` header and `Authorization` header. Generate both credentials with a user holding **Data Sources (View/Edit)** permission.

## Data source integration operations

Third-party vendor integrations use the data source endpoints under `/public_api/appsec/v1/data_source_instances`.

| Operation                 |  Method  | Endpoint / Path                                    |       Required role      | Description                                                                                                                                                  |
| ------------------------- | :------: | -------------------------------------------------- | :----------------------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **List data sources**     |   `GET`  | `/public_api/appsec/v1/data_source_instances`      |      `AppSec Admin`      | Lists all registered AppSec data source integrations. Scope requests with the `type_category` query parameter (for example, `external-vendor-integrations`). |
| **Get data source by ID** |   `GET`  | `/public_api/appsec/v1/data_source_instances/{id}` |      `AppSec Admin`      | Retrieves the configuration, sync status, and repository-scoping metadata for a specific instance.                                                           |
| **Create data source**    |  `POST`  | `/public_api/appsec/v1/data_source_instances`      |      `AppSec Admin`      | Creates a custom push-based collector. The request body `type` supports `COLLECTOR` only.                                                                    |
| **Update data source**    |   `PUT`  | `/public_api/appsec/v1/data_source_instances/{id}` |      `AppSec Admin`      | Updates the selection type, selected repositories, external projects, or unique properties of a data source instance.                                        |
| **Delete data source**    | `DELETE` | `/public_api/appsec/v1/data_source_instances/{id}` |      `AppSec Admin`      | Deletes the specified data source instance.                                                                                                                  |
| **Upload SAST findings**  |  `POST`  | `/public_api/appsec/v1/collectors/{collectorId}`   | n/a _(Collector Scoped)_ | Ingests custom third-party SARIF v2.1.0 payloads from CI/CD workflows.                                                                                       |
