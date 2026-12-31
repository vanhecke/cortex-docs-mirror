# Manage Criteria via the public API
> Create, retrieve, list, and delete application grouping criteria through the public API.
Applies to: APPSEC
src: application-security/application-security-posture-management-aspm/applications/defining-business-applications/manage-criteria-via-the-public-api

## Manage criteria via the public API

The [Criteria Public API](../../../../api/aspm-cicd-and-application-security/aspm-cicd-and-application-security-overview.md) enables programmatic creation, retrieval, listing, and deletion of application grouping rules for infrastructure-as-code and onboarding automation.

## API prerequisites

| Requirement | Description |
|---|---|
| API key | A valid Cortex Cloud API key generated from the console |
| API key role | The key must have the AppSec Admin role or a custom role with access to ASPM application resources (Criteria and Applications) |
| Base URL | `https://api-<your FQDN>`, where `<your FQDN>` is your tenant's fully qualified domain name |
| Authentication | The `x-xdr-auth-id` header with the API key ID, and the `Authorization` header with the API key |

## API workflow overview

A standard workflow for managing criteria through the public API follows the sequence below:

1. **Authenticate**: Include the `x-xdr-auth-id` and `Authorization` headers with the API key ID and API key in every request.
2. **Create**: Send a `POST` request with the criteria definition (name, type, configuration).
3. **List** or **Get**: Retrieve criteria using `GET` to verify creation or inspect the current state.
4. **Delete**: Use `DELETE` to remove deprecated criteria to maintain inventory hygiene.

## Supported API operations

The API uses the base path `/public_api/appsec/v1/application/criteria` and supports these operations:

| Operation | Method | Endpoint | Description |
|---|---|---|---|
| `List all criteria` | GET | `/all` | Retrieve all criteria with pagination support |
| `Get criteria` | GET | `/{criteriaId}` | Retrieve a specific criteria by the unique identifier |
| `Create criteria` | POST | `/` | Create a new criteria to automate application grouping and discovery. You can create two types of criteria:

- **Code Criteria**: Group your repositories and their connected runtime or deployment assets to automatically generate business applications based directly on your VCS structure
Examples: Create a Code Criteria with organization grouping within a provider, project grouping within a provider, or repository grouping across providers

- **Cloud Criteria**: Cloud Criteria group assets by one or more tag keys within a single cloud account. Each unique tag key-value combination automatically produces one application
Examples: Create a Cloud Criteria using tag-based grouping to organize assets within a specific cloud provider account (such as AWS, GCP, or Azure)

|
| `Delete criteria` | DELETE | `/{criteriaId}` | Delete a criteria by the unique identifier |

## Reference

Explore the API for detailed configurations and schemas to manage criteria at scale or as part of automation pipelines.

* **API documentation**: For the complete technical reference, including full request schemas, field validation rules, and authentication, refer to the [Cortex Cloud Application Security Criteria API documentation](../../../../api/aspm-cicd-and-application-security/criteria.md).
