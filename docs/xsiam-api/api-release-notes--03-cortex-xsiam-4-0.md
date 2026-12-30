# What's new in this release

Path: Cortex XSIAM APIs > What's new in this release
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/api-release-notes
Products: cortex-xsiam
Part: 3 of 5
## Cortex XSIAM 4.0

**Agent Configurations**
- Details: No API changes. The Agent Configurations endpoints are now documented in the Cortex Platform section, under **Endpoint Management**.

**Alert Notification Rules**
- Details: **Updated Paths**- `POST /platform/notifications/v1/rule` and `PUT /platform/notifications/v1/rule/{rule_uuid}`: Added forwarding to AWS Security Hub applications. AWS Security Hub forwarding is supported only with the `alert` (Issues) forward type.- `GET /platform/notifications/v1/list-rules`: Added `total_count` to the response metadata.**Schemas Added**- `SecurityHubForwardSource`, `FilterGroup`, `FilterCondition`.

****
- Details: 

**Application Security (AppSec)**
- Details: **Paths Added**- `POST /public_api/appsec/v1/policies/exceptions`: Create a policy exception, which excludes matching findings from the policies it is bound to.- `GET /public_api/appsec/v1/policies/exceptions`: List policy exceptions, optionally filtered by ID, status, or creator.- `PATCH /public_api/appsec/v1/policies/exceptions/{id}`: Update a policy exception.- `DELETE /public_api/appsec/v1/policies/exceptions/{id}`: Delete a policy exception.- `POST /public_api/appsec/v1/policies/exceptions/{id}/status`: Approve or reject a policy exception.- `POST /public_api/appsec/v1/attestation/public-key/add`, `/update`, and `/is-key-type-supported`; `GET .../public-key/get`, `/list`, and `/is-key-exist`; `DELETE .../public-key/delete`: Manage the public keys used to verify artifact attestations.- `POST /public_api/appsec/v1/attestation/pipelines-with-signing`: List the pipelines that perform artifact signing.- `POST /public_api/appsec/v1/attestation/verify-keys-for-pipeline`: List the public keys that verify a pipeline.- `POST /public_api/appsec/v1/application/import`: Bulk create or update Business Application assets from CSV content.- `GET /public_api/appsec/v1/application/csv-template`: Download a CSV template for the bulk application import.**Updated Paths**- SBOM management: `GET /public_api/appsec/v1/sbom/repository/{repoId}` is now `GET /public_api/appsec/v1/sbom/repository`, and `GET /public_api/appsec/v1/sbom/organization/{orgName}` is now `GET /public_api/appsec/v1/sbom/organization`. The repository ID and organization name are now passed as the required `repoId` and `orgName` query parameters.- `GET /public_api/appsec/v1/package_explorer/packages/{name}/versions/{version}`: Corrected a malformed documented path (`/get /public_api/...`).- `POST /public_api/appsec/v1/policies` and `PUT /public_api/appsec/v1/policies/{policyId}`: Added `exceptionIds` to bind policy exceptions, and `onlyApplyToAiScanner`.
Added the `ide` and `preReceive` triggers, with the `reportIde`, `reportPreReceive`, and `blockPreReceive` actions.- `GET /public_api/appsec/v1/policies` and `GET /public_api/appsec/v1/policies/{policyId}`: Responses now use the `PublicPolicy` schema.**Updated Schemas**- `CreateApplicationRequest` and `UpdateApplicationRequest`: Replaced `devOpsOwner`, `devOwner`, and `productManager` with `devopsItOwners`, `securityChampionOwners`, and `vpEngOwners`. Added `applicationExposure`, `dataClassification`, `deploymentType`, `status`, `type`, `tags`, `notificationLink`, and `ticketingLink`.- `FindingType`: Added `ATTESTATION`, `DAST`, `IMAGE_MISCONFIGURATIONS`, and `MALICIOUS_PACKAGE`.- `ConditionOperators`: Added `STARTS_WITH`.- `CreationType`: Added `Import`.**Schemas Added**- `PolicyException`, `CreatePolicyExceptionRequest`, `UpdatePolicyExceptionRequest`, `PolicyExceptionStatusRequest`: Policy exception types.- `AddPublicKeyRequest`, `UpdatePublicKeyRequest`, `PublicKeyMetadata`, `PublicKeyWithMaterial`: Attestation public key types.- `CsvImportRequest`, `ImportApplicationsResponse`: Bulk application import types.- `PublicPolicy`: Policy response type.**Schemas Removed**- `Policy` and `PolicyTrigger`: Replaced by `PublicPolicy`.

****
- Details: 

**Asset Compliance**
- Details: No Changes in this release.

**Broker VM**
- Details: **Updated Paths (on-appliance)**- `POST /public_api/v1/register`: Added `enforced` to re-register a broker that is already registered and move it to a different tenant, and `keep_persistence` to retain buffered logs during an enforced registration. Added a `503` response, returned with `Retry-After`, when an enforced registration is already in progress.**Updated Paths (tenant-side)**- Request bodies are now documented inside the required `request_data` wrapper for `GET /public_api/v1/brokers/`, `GET /public_api/v1/brokers/images/`, `POST /public_api/v1/brokers/{device_id}/`, and `POST /public_api/v1/brokers/{device_id}/applets/wec/wef_cert/`, and for the applet `config` payloads.- Required permissions are now listed by their UI name, **Data Broker > Broker Service > View/Edit**.**Updated Schemas**- `LogBundleStatusResponse`: Added `bundle_id`.

****
- Details: 

**Cases APIs**
- Details: **Updated Paths**- `POST /public_api/v1/case/search`: Added `resolution_sla` and `resolution_timer` as filter and sort fields. Filter them with the `gt` and `lt` operators and a duration such as `1d 23h 1m`.- `POST /public_api/v1/case/update/{case-id}`: Documented the `403` response returned when you change the severity without the Change Severity permission.**Updated Schemas**- `Case`: Added `resolution_sla` and `resolution_timer`.

****
- Details: 

**CIEM**
- Details: No Changes in this release.

**Cloud Consumption**
- Details: **Updated Paths**- `POST /platform/cloud-consumption/v1/details/`, `/over-time/`, and `/per-asset-type/`: The dashboard filters (`from_time`, `to_time`, `cloud_providers`, `cloud_account_ids`, and `asset_group_ids`) are now documented inside the required `request_data` wrapper.

****
- Details: 

**Cloud Onboarding**
- Details: **Paths Added — Manual onboarding**- `POST /public_api/v1/cloud_onboarding/get_manual_connector_identifiers`: Generate the identifiers and `manual_details` template needed to provision a cloud instance manually.- `POST /public_api/v1/cloud_onboarding/create_instance`: Create a cloud instance from manually provisioned CSP resources.- `POST /public_api/v1/cloud_onboarding/get_edit_instance_details`: Retrieve the editable configuration of a cloud instance, including pending changes.- `POST /public_api/v1/cloud_onboarding/edit_manual_instance`: Edit a manually onboarded cloud instance.- `POST /public_api/v1/cloud_onboarding/manual_update_and_resolve`: Mark a manually onboarded instance as updated after you redeploy its authentication template.- `POST /public_api/v1/cloud_onboarding/resolve_connector_security_capabilities`: Retrieve the additional security capabilities available for a cloud provider, scope, and partition.- `POST /public_api/v1/cloud_onboarding/get_custom_template_fields` and `create_custom_connector`: Manually connect a pending cloud instance when its deployed template's notification doesn't reach Cortex.- `POST /public_api/v1/cloud_onboarding/get_custom_connector_fields` and `edit_custom_connector`: Apply a pending edit to a manually connected cloud instance.- `POST /public_api/v1/cloud_onboarding/delete_instance_template`: Delete an integration instance template.**Paths Added — Cloud account scan configuration**- `POST /public_api/v1/cloud_onboarding/get_account_scan_config`: Retrieve the effective scan configuration of a cloud account.- `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config`: Apply one scan configuration to multiple cloud accounts.- `POST /public_api/v1/cloud_onboarding/bulk_clear_account_scan_config`: Clear per-account scan configuration overrides so that accounts inherit the instance default.**Updated Paths**- Added IBM Cloud (`IBM_CLOUD`) as a cloud provider.
IBM Cloud supports the `ACCOUNT` scope and the `MANAGED` scan mode.- Added the GCP `GOV` partition (Assured Workloads), with cloud scan and outpost scan.- `POST /public_api/v1/cloud_onboarding/create_outpost_template` and `edit_outpost`: Added outpost regions.- `POST /public_api/v1/cloud_onboarding/get_azure_approved_tenants` and `get_identifiers`: Request bodies are now documented inside the required `request_data` wrapper.**Updated Schemas**- `InstanceScopeModifications`: Added `onboard_only_mode` to onboard a cloud instance without starting environment scanning.- `InstanceAdditionalCapabilities`: Added `asset_discovery_key_vault` (Azure only) to grant read access to Azure Key Vault for asset discovery.**Schemas Added**- `CreateInstanceRequestData`, `EditManualConnectorInstanceRequestData`, `CreateCustomConnectorRequestData`, `EditCustomConnectorRequestData`, `CustomFieldsResponse`: Manual onboarding types.- `AccountScanConfig`, `InstanceScanConfig`, `BulkSetAccountScanConfigRequestData`, `BulkClearAccountScanConfigRequestData`: Scan configuration types.

****
- Details: 

**Compliance**
- Details: **Paths Added**- `POST /public_api/v1/compliance/reports/generate-download-url`: Generate a time-limited URL to download the PDF or CSV file of an archived compliance assessment report.**Updated Schemas**- `ComplianceReport`: Added `REPORT_ID`, `STANDARD_NAME`, `ASSESSMENT_PROFILE`, `ASSESSMENT_PROFILE_ID`, `ASSET_GROUP`, `SCORE`, `CONTROLS_STATUS`, `FAILED_CONTROLS_SEVERITY`, `EVALUATION_TIME`, and `CSV_FILE_DELETED`.

****
- Details: 

**Cortex Platform**
- Details: **Paths Added**- `POST /public_api/v1/abioc/override`: Override the severity of one or more severity variations of an analytics (ABIOC) detection rule.- `POST /public_api/v1/endpoints/downgrade`: Roll the agent on the specified endpoints back to an earlier version.- `POST /public_api/v1/asm_management/get_attributed_organizations`: List the attributed organizations in your tenant. Use the returned IDs or names in the required `attributed_organizations` field of `upload_asm_data`.**Updated Paths**- `POST /public_api/v1/asm_management/upload_asm_data`: Replaced `business_units` with the required `attributed_organizations` field. Assign uploaded assets to at least one attributed organization.- `POST /public_api/v1/distributions/create`: Restructured the request into installer packages (`standalone`, `ecs_fargate`, `serverless`, `caas_embedded`, and `tanzu`) and Kubernetes deployment packages (`kubernetes` and `helm`). Added `agent_type` (`standard`, `targeted`, or `cloud_optimized`) and `endpoint_tags`.- `POST /public_api/v1/profiles/prevention/add` and `/edit`: Added `targeted_modules` and `cloud_optimized_modules`.- `POST /public_api/v1/profiles/prevention/get_modules`: Added `agent_type`.- `POST /public_api/v1/assets` and `GET /public_api/v1/assets/{id}`: Added the `xdm.asset.owners` and `xdm.asset.owners_obj` asset owner fields, and filtering by owner.- `POST /public_api/v1/dashboards/insert`: Added `dynamic_layout`.- `POST /public_api/v1/correlations/insert`, `/get`, and `/delete`: Corrected required fields, enum values, and types.
Added `action`, `alert_type`, `alert_domain`, and `lookup_mapping`, and made `crontab` required.- `POST /public_api/v1/scheduled_queries/list`, `/insert`, and `/delete`: The required permission is now **Search > Scheduled Queries** (View for list; View/Edit for insert and delete), instead of Instance Administrator.- `POST /public_api/v1/dashboards/get`, `/insert`, and `/delete`: The required permission is now **Dashboards & Reports > Dashboards**, instead of Instance Administrator.- `POST /public_api/v1/widgets/insert` and `/delete`: The required permission is now **Dashboards & Reports > Dashboards > Create Dashboards** or **Dashboards & Reports > Reports > Create Report Templates** for insert, and **Dashboards & Reports > Dashboards** or **Dashboards & Reports > Reports** for delete, instead of Instance Administrator.- `POST /public_api/v1/widgets/get`: Corrected the required permission to **Dashboards & Reports > Dashboards** or **Dashboards & Reports > Reports**.- `POST /public_api/v1/assets`, `POST /public_api/v1/rbac/get_users`, and `POST /public_api/v1/profiles/prevention/get_modules`, `/add`, and `/edit`, and `POST /public_api/v1/profiles/add_signer_cn_to_allowlist`: Request bodies are now documented inside the required `request_data` wrapper.- `POST /public_api/v1/assets` and the asset group endpoints: Removed the unsupported `JSON_OVERLAPS`, `JSON_ARRAY_CONTAINED_IN`, and `JSON_OVERLAPS_NOT` filter operators.- `POST /public_api/v1/api_keys/get_api_keys` and `POST /public_api/v1/widgets/get`: Clarified pagination and filtering.**Schemas Added**- `CreateInstallerDistributionRequest`, `CreateDeploymentDistributionRequest`, `AgentType`: Distribution request types.- `AddProfileRequest`, `EditProfileRequest`, `GetModulesRequest`: Prevention profile request types.

****
- Details: 

**CSPM Policies**
- Details: No Changes in this release.

**CWP**
- Details: **Updated Paths**- `GET /public_api/v1/assets/{assetID}/sbom`: Replaced the `attributes` query parameter with `fields`. Updated `format` values to `json` and `xml`, and `output_format` values to `cyclonedx1.4`, `spdx2.3`, and `spdx3.0`.**Schemas Added**- `SBOM`, `CycloneDX14`, `SPDX23Document`, `SPDX30Document`, `SBOMErrorResponse`: SBOM response types for each output format.

****
- Details: 

**Disable Prevention Rule**
- Details: **Updated Paths**- `POST /public_api/v1/disable_prevention/add`, `/edit`, and `/fetch`: Added `suppress_issue`. When `true`, no issue, alert, or endpoint notification is generated for matching activity. Requires Cortex XDR agent 9.4 or later.**Schemas Added**- `SuppressIssue`.

****
- Details: 

**External Application Management**
- Details: **Updated Paths**- Added the AWS Security Hub (`aws_security_hub`) application type for forwarding issues to AWS Security Hub.**Schemas Added**- `SecurityHubConnectionConfig`: AWS Security Hub connection settings.

****
- Details: 

**Forensics**
- Details: No Changes in this release.

**IAM Platform**
- Details: **Paths Added**- `POST /public_api/v1/iam/user`: Create an SSO (IdP) user.- `DELETE /public_api/v1/iam/user`: Delete an SSO (IdP) user.- `POST /public_api/v1/object/get_access`: Retrieve the general access setting of an object and the role of every principal that can access it.- `POST /public_api/v1/object/set_general_access`: Set the general access of an object.- `POST /public_api/v1/object/update_access_entries`: Grant, change, or revoke the access of principals to an object.- `POST /public_api/v1/object/change_ownership`: Transfer ownership of an object to a user.**Updated Paths**- `GET /platform/iam/v1/user-group` and `POST /platform/iam/v1/user-group`: Clarified how roles are inherited through nested user groups.**Schemas Added**- `SsoUserCreateRequest`, `SsoUserDeleteRequest`, `SsoUser`: SSO user types.- `AclObjectGetAccessRequest`, `AclObjectSetGeneralAccessRequest`, `AclObjectUpdateAccessEntriesRequest`, `AclObjectChangeOwnershipRequest`: Object access types.

****
- Details: 

**Integrations**
- Details: **Updated Paths**- `POST /xsoar/public/v1/settings/integration/search` and `POST /xsoar/public/v1/settings/integration/fetch-history`: Documented the `sum_hour`, `sum_day`, and `sum_week` fetch totals — the combined number of incidents, events, indicators, assets, and credentials that an integration instance pulled over the last hour, 24 hours, and 7 days.- `PUT /xsoar/public/v1/settings/credentials`: Clarified how to create and update credentials, including optimistic locking with `primaryTerm` and `sequenceNumber`.

****
- Details: 

**Issues APIs**
- Details: **Paths Added**- `POST /public_api/v1/issue/exclusion_rules/search/`: Retrieve issue exclusion rules.- `POST /public_api/v1/issue/exclusion_rules/add/`: Add an issue exclusion rule. Set `apply_on_existing_issues` to also exclude existing matching issues.- `POST /public_api/v1/issue/exclusion_rules/edit/`: Edit an issue exclusion rule.- `POST /public_api/v1/issue/exclusion_rules/delete/`: Delete an issue exclusion rule.**Updated Paths**- `POST /public_api/v1/issue/search`: Added `xdm.resolution_sla` and `xdm.resolution_timer` as filter and sort fields.- `POST /public_api/v1/issue/{issue-id}`: Documented the `403` response returned when you change the severity without the Change Severity permission.**Updated Schemas**- `Issue`: Added `asset_group_names`.**Schemas Added**- `ExclusionRuleCondition`.

****
- Details: 

**Managed Services**
- Details: **Updated Paths**- All Managed Services (MTH) endpoints: Request bodies are now documented inside the required `request_data` wrapper.

****
- Details: 

**Restore Distributions**
- Details: No Changes in this release.

**Unified Rules**
- Details: No Changes in this release.

**UVEM**
- Details: **Updated Paths**- `POST /vulnerability-management/v1/vulnerability-finding/search`: Added `page_size` (default `1000`, maximum `10000`).- `POST /vulnerability-management/v1/vulnerability-finding/snapshot`: Added an optional `filter` block.- Documented `ARRAY_OVERLAPS` as the operator for filtering on `ASSET_GROUP_IDS`.- `GET /public_api/vulnerability-management/v1/external-scans/assets/jobs/{job_id}`: Clarified that the `COMPLETED_WITH_ERRORS` status doesn't necessarily mean that data was lost.

****
- Details: 

**Vulnerability Intelligence**
- Details: No Changes in this release.

**YARA Rules and Scans**
- Details: **New section**The YARA Rules and Scans APIs let you manage YARA custom detection rules and run on-demand YARA scans on endpoints.**Paths Added**- `POST /public_api/v1/yara/insert/`: Add YARA rules.- `POST /public_api/v1/yara/get/`: Retrieve YARA rules, with filtering, sorting, and pagination.- `POST /public_api/v1/yara/delete/`: Delete YARA rules.- `POST /public_api/v1/endpoints/start_yara_scan/`: Start a YARA scan on the selected endpoints.- `POST /public_api/v1/endpoints/abort_yara_scan/`: Abort a running YARA scan.

****
- Details: 

