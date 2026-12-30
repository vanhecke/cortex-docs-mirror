# What's new in this release

Path: Cortex Cloud APIs > What's new in this release
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/api-release-notes
Products: cortex-cloud
Part: 4 of 4
## Cortex Cloud 2.1

**Agent Configurations**
- Details: No Changes in this release.

**Application Security (AppSec)**
- Details: **Updated Schemas**- `AppsecPolicyTriggersandActions`: Added `ciImage` and `imageRegistry` trigger configurations.- `ConditionOperators`: Added `CONTAINS_IN_LIST`, `JSON_WILDCARD`, `RANGE`, and `RELATIVE_TIMESTAMP`.- `CreateRequest`: Added `enabled`, `suggestionId`, and `userSbac`.- `FindingType`: Updated enum values (e.g., `VULNERABILITY`, `CODE_WEAKNESS`).- `Integration`: Added `scanTypes`, `statusDetails`, and `tenantId`.- `Policy`: Added `overrideIssueSeverity`, `scopeFields`, `suggestionHash`, and `suggestionId`.**Schemas Added**- `BillingErrorResponse`: Error schema for billing-related endpoints.- `ConditionValue`: Structured value for range and key-value matching.- `EmailOrigin`: Enum for user email sources (`API`, `GIT`).- `IntegrationStatusDetails`: Detailed status for data source components.- `RepositoryUser`: Detailed schema for repository contributors.- `Transporter`: Configuration for secure communication with private data sources.- `UnifiedAction`: Consolidated enum for all possible policy actions.**Paths Added**- `GET /public_api/appsec/v1/billing/contributors`: Retrieve active contributors for billing.- `POST /public_api/appsec/v1/collectors/{collectorId}`: Upload 3rd party SARIF findings.**Updated Paths**- `POST /public_api/appsec/v1/policies`: Detailed rules for finding types.**Deprecated Paths**The following Integrations API endpoints are deprecated:- `GET /public_api/appsec/v1/integrations`- `POST /public_api/appsec/v1/integrations`- `GET /public_api/appsec/v1/integrations/{integrationId}`- `PUT /public_api/appsec/v1/integrations/{integrationId}`- `DELETE /public_api/appsec/v1/integrations/{integrationId}`**Note**: The deprecated endpoints will continue to function temporarily for backward compatibility. However, they will not receive further enhancements or updates.
A formal sunset date will be announced in a future release.**Replacement Paths**The Integrations APIs are replaced with the following Data Source Instances API endpoints:- `GET /public_api/appsec/v1/data_source_instances`- `POST /public_api/appsec/v1/data_source_instances`- `GET /public_api/appsec/v1/data_source_instances/{id}`- `PUT /public_api/appsec/v1/data_source_instances/{id}`- `DELETE /public_api/appsec/v1/data_source_instances/{id}`

****
- Details: 

**Asset Compliance**
- Details: No Changes in this release.

**CIEM**
- Details: No Changes in this release.

**Cloud Onboarding**
- Details: **Updated Schemas**- `CreateInstanceTemplateRequestData`: Added `ALIBABA_CLOUD` and `gcp_workspace`.- `EditInstanceRequestData`: Added `ALIBABA_CLOUD`, `connector_name`, and `gcp_workspace`.- `InstanceAdditionalCapabilities`: Added `automation`, `automation_log_level`, and `kubernetes_security`.**Schemas Added**- `AccountItem`: Added schema for cloud account items.- `EditOutpostRequest`: Added schema for outpost edit requests.- `EditOutpostRequestData`: Added schema for outpost edit request data.- `InstanceListItem`: Added schema for cloud instance list items.**Updated Paths**- Terminology shift from "integration instance" to "cloud instance" across all endpoints.- `POST /public_api/v1/cloud_onboarding/edit_outpost`: Updated request/response schemas.

****
- Details: 

**Compliance**
- Details: No Changes in this release.

**Cortex Cloud Platform**
- Details: **Updated Schemas**- `ErrorResponse`: Standardized error structure.**Schemas Added**- `CreateIssueException`: Schema for creating issue exceptions.- `IssueException`: Full object representation for issue exceptions.- `EditPreventionPolicyRequest`: Wrapper for prevention policy edit requests.- `EditPreventionPolicyRequestData`: List of rule edits to apply.- `PreventionPolicyEditParameters`: Parameters for editing prevention rules.- `TargetFilter`: Structured condition tree for targeting endpoints.- `SearchCondition`: Individual filter criteria.- `SuccessResponse`: Simple boolean success indicator.**Paths Added**- `POST /public_api/v1/issue_exceptions/`: Create issue exceptions.- `POST /public_api/v1/issue_exceptions/disable/`: Disable exceptions.- `POST /public_api/v1/issue_exceptions/search/`: Search exceptions.- `POST /public_api/v1/policies/prevention/edit`: Atomic prevention rule edits.**Updated Paths**- `POST /public_api/v1/distributions/create`: Added `caas_embedded` package type.**Spec reorganization**The Issues, Cases, and Issue Exceptions endpoint groups have been relocated out of the platform spec into dedicated standalone specs (`issues-papi.json`, `cases-papi.json`). Operations and contracts are unchanged. See the new "Issues APIs" and "Cases APIs" entries above.

****
- Details: 

**Cases APIs**
- Details: **Standalone spec published**Cases endpoints now live in a dedicated standalone spec (`cases-papi.json`), separated from the platform spec for cleaner navigation. No contract changes — same operations, schemas, and components.**Paths included**- `POST /public_api/v1/case/search`: Search and filter cases.- `POST /public_api/v1/case/update/{case-id}`: Update an existing case.- `POST /public_api/v1/case/artifacts/{case-id}/`: Retrieve case artifacts.- `POST /public_api/v1/case/schema`: Retrieve the case field schema.- `POST /public_api/v1/entries/get`: Retrieve case entries.- `POST /public_api/v1/entries/insert`: Add an entry to a case or alert War Room.**Schema and description alignments**- `Case`: Updated field types, descriptions, and required-field lists to align with current API behavior.- `CaseArtifact`: Updated to reflect the current artifact structure.- `UpdateCase`: Updated request schema for case updates.

****
- Details: 

**Issues APIs**
- Details: **Standalone spec published**Issues endpoints now live in a dedicated standalone spec (`issues-papi.json`), separated from the platform spec for cleaner navigation. No contract changes for the relocated endpoints.**Paths included**- `POST /public_api/v1/issue`: Create a new issue.- `POST /public_api/v1/issue/{issue-id}`: Update an existing issue.- `POST /public_api/v1/issue/search`: Search and filter issues.- `POST /public_api/v1/issue/schema/`: Retrieve the dynamic issue field schema (trailing slash; aligned with current API behavior).- `POST /public_api/v1/issue_exceptions/`: Create an issue exception.- `POST /public_api/v1/issue_exceptions/disable/`: Disable an issue exception.- `POST /public_api/v1/issue_exceptions/search/`: Search issue exceptions.**Schema and description alignments**The `Issue` schema and `issue/search` response wrapper have been updated to reflect current API behavior:- `Issue`: Added 11 fields previously missing from the documented schema: `action_status`, `agentic_assistant_id`, `agentic_response_conversation_id`, `agentic_response_status`, `asset_cloud_account_names`, `asset_external_provider_ids`, `case_ids`, `exception_expiration`, `exception_ids`, `initial_evidence`, `is_excepted`.- `issue/search` response wrapper: Renamed `total_count → TOTAL_COUNT`, `result_count → FILTER_COUNT`, and `issues → DATA` to match current API behavior.- `issue/schema/` response wrapper: Updated from `reply.data` to `reply.DATA`.- `IssueSchemaField.data_type` example: Expanded to include `TEXT`, `BIGINT`, `INT`, `FLOAT`, `BOOLEAN`, `TIMESTAMP`, `ENUM`, `JSON`, `COMPLEX`, and `ARRAY` representative values returned by the API.

****
- Details: 

**CSPM Policies**
- Details: No Changes in this release.

**CWP**
- Details: No Changes in this release.

**Detection Rules**
- Details: No Changes in this release.

**IAM Platform**
- Details: No Changes in this release.

**UVEM**
- Details: **Bring Your Own Scanner (BYOS)**Import vulnerability findings from external scanners into Cortex vulnerability management.**Paths Added**- `POST /public_api/vulnerability-management/v1/external-scans/assets`: Submit assets and CVE findings from a third-party scanner; returns a `job_id` for async status polling.- `GET /public_api/vulnerability-management/v1/external-scans/assets/jobs/{job_id}`: Poll the status of a BYOS import job.**Schemas Added**- `VulnerableAssetImportRequest`, `VulnerableAssetImportResponse`, `ImportJobResponse`.

****
- Details: 

**Vulnerability Intelligence**
- Details: **Updated Schemas**- `VulnerabilityFinding`: Comprehensive schema for CVE/asset records.**Schemas Added**- `FilterBlock`: Logical filter block supporting AND/OR connectors.- `FilterTriplet`: Individual filter condition.- `FindingsErrorResponse`: Standardized error response.- `FindingsSortObject`: Sort criteria for findings.- `GetVulnerabilityFindingByIdResponse`: Response for single finding lookups.- `GetVulnerabilityFindingsRequest`: Request for paginated searches.- `GetVulnerabilityFindingsResponse`: Response for paginated searches.- `GetVulnerabilityFindingsSnapshotRequest`: Parameters for bulk snapshot exports.- `TimeframeAbsolute`: Absolute time range schema.**Paths Added**- `POST /vulnerability-management/v1/vulnerability-finding/search/`: Paginated search.- `POST /vulnerability-management/v1/vulnerability-finding/snapshot/`: Bulk export (NDJSON).- `POST /vulnerability-management/v1/vulnerability-finding/{platform_id}`: Get finding by ID.

****
- Details: 

## Cortex Cloud 2.0

**Application Security**
- Details: **Schemas Added**- `ApplicationAssetSelectionFilter`: Defines filter criteria to dynamically select application assets.- `ApplicationAssetSelectionFilterValues`: Container for filter values used to match application assets (orgUrl, repositoryId, projectUrl, etc.).- `ManualAndRunCriteriaApplicationAssetSelectionFilter`: Specific filter for manual and run criteria.- `ApplicationMetadataCode`: Metadata for code-based assets, including business owner and criticality.- `BusinessOwnerMetaData`: Enum for business owner types (`organizationOwner`, `projectOwner`, etc.).- `CodeCriteriaConfig`: Configuration for code-based criteria, including unification settings.- `CriteriaDTOCode`: Detailed data transfer object for code criteria.- `IACSecurity`: Configuration for Infrastructure as Code (IaC) security scanners.- `secretsSecurity`: Configuration for secrets security scanners.- `CriteriaType.Code`: Enum for criteria types.**Updated Schemas**- `ApplicationAssetSelection`: Updated description and properties.- `ApplicationConfigurationSettings`: Added `sla` (Service Level Agreement) configurations for different severity levels (CRITICAL, HIGH, MEDIUM, LOW).- `CreateApplicationRequest`: Updated required fields and added detailed descriptions for owners (DevOps, Dev, Product Manager).- `DetectionRule`: Extensive updates to properties including `detectionMethod`, `frameworks`, and `scanner`.- `ExtendedFields`: Added `unifyAcrossProviders` and `unifyWithinProvider` flags.- `FrameworkName`: Expanded enum with many new values (e.g., `CI_CD_GITHUB_REPO`, `TERRAFORMPLAN`, `OPENAPI`).**Paths Added**- None**Updated Paths**- GET `/public_api/appsec/v1/application`: Updated descriptions and added mandatory `Authorization` and `x-xdr-auth-id` headers.- POST `/public_api/appsec/v1/application`: Updated descriptions and added mandatory `Authorization` and `x-xdr-auth-id` headers.

****
- Details: 

**Cloud Onboarding**
- Details: **Updated Schemas**- `CreateInstanceTemplateRequestData`: Added `cloud_partition` field (COMMERCIAL/GOV) to `request_data`.- `CreateOutpostTemplateRequestData`: Added `cloud_partition` field (COMMERCIAL/GOV) to `request_data`.- `EditInstanceRequestData`: Added `cloud_partition` field (COMMERCIAL/GOV) to `request_data`.- `ListCloudProviderRegionsRequestData`: Added `cloud_partition` field (COMMERCIAL/GOV) to `request_data`.- `ListCloudProviderRegionsResponse`: Changed `reply` type from `object` to `array` and updated its items to include `name`, `value`, and `type`.**Schemas Added**- None**Paths Added**- None**Updated Paths**- POST `/public_api/v1/cloud_onboarding/create_instance_template`: Updated request body examples to include `cloud_partition`.- POST `/public_api/v1/cloud_onboarding/edit_instance`: Updated request body examples to include `cloud_partition`.- POST `/public_api/v1/cloud_onboarding/get_azure_approved_tenants`: Added `cloud_parition` to the request body schema.- POST `/public_api/v1/cloud_onboarding/get_instance_details`: Updated summary from "Get integration instance details" to "Get cloud instance details" and updated response examples to include `cloud_partition`.**Note**: The primary change in this version is the introduction of the `cloud_partition` parameter across onboarding APIs to support both `COMMERCIAL` and `GOV` (government) cloud environments.

****
- Details: 

**Compliance**
- Details: No Changes in this release.

**Cortex Cloud Platform**
- Details: The following new APIs have been added under Endpoint Management:- `POST /public_api/v1/distributions/get_distributions`- `POST /public_api/v1/endpoints/get_profiles`- `POST /public_api/v1/legacy_exceptions/get_modules`- `POST /public_api/v1/legacy_exceptions/fetch`- `POST /public_api/v1/legacy_exceptions/add`- `POST /public_api/v1/legacy_exceptions/edit`- `POST /public_api/v1/legacy_exceptions/delete`**Updated Paths**- POST /public_api/v1/distributions/create: Updated serverless support

****
- Details: 

**Cloud CIEM**
- Details: No Changes in this release.

**Compute(CWP)**
- Details: The following new APIs have been added:- `POST /public_api/v1/cwp/registry_onboarding/instances`- `GET /public_api/v1/cwp/registry_onboarding/instances/{connectorID}`- `PUT /public_api/v1/cwp/registry_onboarding/instances/{connectorID}`- `DELETE /public_api/v1/cwp/registry_onboarding/instances/{connectorID}`

****
- Details: 

**Detection Rules Management**
- Details: The following new APIs have been added:- `POST /public_api/v1/rule`- `POST /public_api/v1/rule/search`- `GET /public_api/v1/rule/{id}`- `PATCH /public_api/v1/rule/{id}`- `DELETE /public_api/v1/rule/{id}`

****
- Details: 

**Disable Prevention Rule**
- Details: The following new APIs have been added:- `POST /public_api/v1/disable_prevention/get_modules`- `POST /public_api/v1/disable_prevention/fetch`- `POST /public_api/v1/disable_prevention/edit`- `POST /public_api/v1/disable_prevention/add`- `POST /public_api/v1/disable_prevention/delete`

****
- Details: 

**Disable Injection and Prevention Rules**
- Details: The following new APIs have been added:- `POST /public_api/v1/disable_injection_prevention_rules/fetch`- `POST /public_api/v1/disable_injection_prevention_rules/add`- `POST /public_api/v1/disable_injection_prevention_rules/disable`

****
- Details: 

**DSPM**
- Details: No Changes in this release.

**IAM Platform**
- Details: **Schemas Added**- `AssetGroup`- `AssetsScope`- `AssetsScopeRequest`- `CasesIssuesScope`- `CasesIssuesScopeRequest`- `DatasetFilter`- `DatasetsRowsScope`- `EndpointGroupsScope`- `EndpointGroupsScopeRequest`- `EndpointTagsScope`- `EndpointTagsScopeRequest`- `EndpointsScope`- `EndpointsScopeRequest`- `Role`- `Tag`**Updated Schemas**- `UnauthorizedImproperPermissions`: Updated example and properties for the `reply` object; added `data` and `reply` to required fields.- `ApiKeyEditRequest`: Updated descriptions for `comment`, `roles`, and `security_level`.- `RoleCreateRequest`: Updated description for `request_data`.- `ScopeEditRequest`: Added `request_data` properties including `assets`, `cases_issues`, `datasets_rows`, `endpoints`, `tagless_scope`, and `tags_scope`.- `UserEditRequest`: Updated descriptions for `is_hidden`, `phone_number`, `role_id`, `status`, `user_first_name`, `user_groups`, and `user_last_name`.- `UserGroupCreateRequest`: Updated descriptions for `description`, `group_name`, `idp_groups`, `nested_group_ids`, `role_id`, and `users`.- `UserGroupEditRequest`: Updated descriptions for `description`, `group_name`, `idp_groups`, `nested_group_ids`, `role_id`, and `users`.**Paths Added**- None**Updated Paths**- `/platform/iam/v1/api-key/{api_key_id}`: Updated GET response schema and PUT request body description.- `/platform/iam/v1/role`: Updated GET response schema (now uses `Role` schema) and POST request body description.- `/platform/iam/v1/role/permission-config`: Updated GET response schema.- `/platform/iam/v1/scope/{entity_type}/{entity_id}`: Updated GET response schema and PUT request body description.- `/platform/iam/v1/user`: Updated GET response schema.- `/platform/iam/v1/user-group`: Updated GET response schema and POST request body description.- `/platform/iam/v1/user-group/{group_id}`: Updated GET response schema and PUT request body description.

****
- Details: 

**Managed Services**
- Details: The following new APIs have been added:- `POST /public_api/v1/mth/child/add_comment`- `POST /public_api/v1/mth/child/get_comments`- `POST /public_api/v1/mth/child/report/update/assign`- `POST /public_api/v1/mth/child/get_reports_by_source_id`- `POST /public_api/v1/mth/child/get_reports_by_incident_id`

****
- Details: 

**Platform External Application**
- Details: The following new APIs have been added:- `GET /platform/integration/v1/external-application`- `GET /platform/integration/v1/external-application/{application_id}`- `DELETE /platform/integration/v1/external-application/{application_type}/id/{application_id}`

****
- Details: 

**Platform Notifications**
- Details: The following new APIs have been added:- `GET /platform/notifications/v1/list-rules`- `POST /platform/notifications/v1/rule`- `GET /platform/notifications/v1/rule/{rule_uuid}`- `PUT /platform/notifications/v1/update-rule-status/{rule_uuid}`

****
- Details: 

**Trusted Images**
- Details: No Changes in this release.

**UVEM**
- Details: **Schemas Added**- `ScanRequest`: Request model for triggering a vulnerability scan.- `ScanResponse`: Response model for scan trigger operation.- `ScannerType`: Enum for vulnerability scanner types (`CORTEX_NETWORK_SCANNER`, `CORTEX_XDR_AGENT`, `CORTEX_XDR_AGENTLESS`).**Updated Schemas**- `CreatePolicy`: Refined property definitions for `policy_type`, `severity`, and `status` using `allOf`.- `Filter-Input`: Refined `paging` property definition using `allOf`.- `PolicyView`: Refined `POLICY_TYPE` and `SEVERITY` property definitions using `allOf`.**Paths Added**- POST `/public_api/vulnerability-management/v1/scan`**Updated Paths**- `/public_api/uvm_public/v1/create_policy`: Added description to `requestBody`.- `/public_api/uvm_public/v1/list_policies`: Added description to `requestBody`.- `/public_api/uvm_public/v1/update_policy/{id}`: Added description to `requestBody`.

****
- Details: 

**Vulnerability**
- Details: No Changes in this release.
