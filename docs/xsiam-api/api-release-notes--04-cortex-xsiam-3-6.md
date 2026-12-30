# What's new in this release

Path: Cortex XSIAM APIs > What's new in this release
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/api-release-notes
Products: cortex-xsiam
Part: 4 of 5
## Cortex XSIAM 3.6

**Agent Configurations**
- Details: No Changes in this release.

**Application Security (AppSec)**
- Details: **Paths Added**- `GET /public_api/appsec/v1/code-to-cloud/coverage`: Retrieve the Code-to-Cloud coverage ratio — the percentage of assets with a traceable lineage between code and cloud.
Use `direction` to select which way lineage is traced and `type` to select the asset kind.- `GET /public_api/appsec/v1/package_explorer/packages/{name}/versions/{version}`: Retrieve details for a specific package version, including vulnerability counts and where the package is used.- `GET /public_api/appsec/v1/application/{applicationId}/assets/addable`: List assets that can be added to an application.- `GET /public_api/appsec/v1/application/{applicationId}/assets/removable`: List assets that can be removed from an application.- `POST /public_api/appsec/v1/application/{applicationId}/assets/override`: Add or remove assets, overriding the application's asset selection criteria.- `GET /public_api/appsec/v1/application/{applicationId}/assets/overrides`: List the override actions applied to an application.- `DELETE /public_api/appsec/v1/application/{applicationId}/assets/overrides/{actionId}`: Revert a single asset override action.**Updated Schemas**- `CreateOrModifyCustomRuleRequestParams`: Added `category`, `subCategory`, `frameworks`, `cspmRuleId`, and `clonedFromRuleId`.- `DetectionRule`: Added `complianceStandards`, `cspmRuleId`, `cspmTypeId`, and `findingTypeName`.- `CustomRuleScanner`: Added `IAC` and `SECRETS` scanner values.- `GetRulesResponseObject`: Added `nextOffset` to support offset pagination.**Schemas Added**- `CoveragePublicApiResponse`, `CodeToCloudDirection`, `CodeToCloudDashboardType`: Code-to-Cloud coverage response and query enums.- `PackageExplorerResponse`, `PackageType`, `VulnerabilityCounts`, `UsedInCounts`: Package Explorer response types.- `ManageableAsset`, `GetManageableAssetsResponse`, `AddableAssetFilter`, `OverrideAssetsRequest`, `OverrideAssetsResponse`, `ApplicationAssetOverrideResponse`, `RevertOverridesResponse`, `OperationType`: Application asset management types.- `ComplianceStandard`, `Control`: Compliance metadata attached to detection rules.**Schemas Removed**- `IACSecurity` and `secretsSecurity` were replaced by the
`CustomRuleScanner` enum values.

****
- Details: 

**Asset Compliance**
- Details: No Changes in this release.

**Broker VM**
- Details: **New specs published**Broker VM endpoints are now documented in two specs, reflecting the two places a Broker VM is managed from:- **Cortex Broker Public API (tenant-side)** (`broker-papi.yaml`): manage brokers from the Cortex tenant.- **Cortex Broker Direct Public API (on-appliance)** (`broker-direct-papi.yaml`): configure an individual appliance directly.**Paths included (tenant-side)**- `GET /public_api/v1/brokers/`: List brokers.- `GET /public_api/v1/brokers/images/`: List available broker images.- `GET /public_api/v1/brokers/action_status/{action_id}/`: Poll the status of an asynchronous broker action.- `POST /public_api/v1/brokers/registration_token/`: Generate a registration token.- `POST /public_api/v1/brokers/{device_id}/`: Update broker settings.- `POST /public_api/v1/brokers/{device_id}/delete/`, `/reboot/`, `/shutdown/`, `/upgrade/`: Lifecycle actions.- `GET /public_api/v1/brokers/{device_id}/applets/{applet_name}/`, `POST .../activate/`, `.../deactivate/`, `.../config/`: Manage applets.- `POST /public_api/v1/brokers/{device_id}/applets/network_mapper/scan_now/`: Trigger an on-demand network mapper scan.- `POST /public_api/v1/brokers/{device_id}/applets/wec/wef_cert/`: Upload a WEF certificate.- `POST /public_api/v1/brokers/{device_id}/logs/generate/`, `GET .../logs/status/`, `GET .../logs/download/`: Generate and retrieve broker logs.**Paths included (on-appliance)**- `POST /public_api/v1/auth/token`, `POST /public_api/v1/auth/reset-initial-password`: Appliance authentication.- `POST /public_api/v1/register`: Register the appliance with a tenant.- `POST /public_api/v1/network/interface`, `/internal_subnet`, `/ntp`, `/proxy`, `/ssl_certificate`, `/trusted_ca`: Appliance network configuration.- `POST /public_api/v1/logs`: Retrieve appliance logs.

****
- Details: 

**Cases APIs**
- Details: **Paths Added**- `POST /public_api/v1/case/timeline/{case-id}/`: Retrieve the timeline for a case.- `POST /public_api/v1/case/timeline/{case-id}/add_record/`: Add a record to a case timeline.**Updated Paths**- `POST /public_api/v1/case/search`: Added `modification_time` as a supported filter and sort field. `last_update_time` is still accepted for backward compatibility but is deprecated — use `modification_time` instead.**Updated Schemas**- `Case`: Added `access_mode`, `case_team`, `asset_group_ids`, and `asset_group_names`.- `UpdateCase`: Added `access_mode` and `case_team`.- `Asset`: Added `asset_tags` and `asset_group_names`.- Response wrapper: Corrected to return a `reply` object rather than the `err_code` / `err_msg` / `err_extra` shape previously documented.

****
- Details: 

**CIEM**
- Details: **Paths Added**- `GET /public_api/ciem/v1/access/source/{source_uai}`: Retrieve the resources a source identity can access.- `GET /public_api/ciem/v1/access/destination/{destination_uai}`: Retrieve the identities that can access a destination resource.- `GET /public_api/ciem/v1/access/granter/{granter_uai}`: Retrieve the access conferred by a permission-granting entity.- `GET /public_api/ciem/v1/assets/{assetId}/least-privileged-access`: Retrieve a least-privilege access recommendation for an asset.**Deprecated Paths**- `POST /public_api/v1/ciem/access/search` is deprecated. Use the three `GET` access endpoints above instead.**Note**: The deprecated endpoint continues to function for backward compatibility but will not receive further enhancements.**Schemas Added**- `CiemAccessGetRequest`, `CiemAccessGetResponse`, `CiemAccessGetEntry`, `GetFilterObject`: Request/response types for the access GET endpoints.- `CustomLeastPrivilegedAccessResponseDto`, `LeastPrivilegedPermissionVerdict`, `RecommendationSnippetsDto`: Least-privilege recommendation types.

****
- Details: 

**Cloud Consumption**
- Details: **New spec published**Cortex Platform Cloud Consumption Dashboard REST APIs (`cloud-consumption-papi.yaml`) report credit consumption and licensing posture.**Paths Added**- `POST /platform/cloud-consumption/v1/details/`: Retrieve detailed consumption records.- `POST /platform/cloud-consumption/v1/over-time/`: Retrieve consumption trends over a time range.- `POST /platform/cloud-consumption/v1/per-asset-type/`: Retrieve consumption broken down by asset type.- `GET /platform/cloud-consumption/v1/license-posture/`: Retrieve posture license entitlement and usage.- `GET /platform/cloud-consumption/v1/license-runtime/`: Retrieve runtime license entitlement and usage.- `POST /public_api/v1/system/get_tenant_info/`: Retrieve tenant information.

****
- Details: 

**Cloud Onboarding**
- Details: **Updated Schemas**- `InstanceAdditionalCapabilities`: Added `upload_files_to_wildfire` to control whether scanned files are uploaded to WildFire.- `InstanceAuditLogsConfig`: Added `is_control_tower_byob` for AWS Control Tower bring-your-own-bucket audit log collection.- `InstanceScopeModifications`: Added `organizational_units`, `folders`, and `management_groups` for scoping onboarding across AWS OUs, GCP folders, and Azure management groups.**Schemas Added**- `InstanceOUConfig`: Organizational unit configuration for scoped onboarding.

****
- Details: 

**Compliance**
- Details: No Changes in this release.

**Cortex Platform**
- Details: **Paths Added**- `POST /public_api/v1/tags/agents/create`: Create an endpoint tag.

****
- Details: 

**CSPM Policies**
- Details: No Changes in this release.

**CWP**
- Details: No Changes in this release.

**Detection Rules**
- Details: No Changes in this release.

**Forensics**
- Details: **New spec published**Cortex XSIAM Forensics REST API (`forensics-papi.json`) supports forensic investigations and evidence collection.**Paths Added**- `POST /public_api/v1/forensics/investigations`: Create or retrieve forensic investigations.- `POST /public_api/v1/forensics/investigations/collections`: Manage collections within an investigation.- `POST /public_api/v1/forensics/investigations/collections/get_data`: Retrieve collected data.- `POST /public_api/v1/forensics/investigations/collections/hunt`: Run a hunt across collected data.- `POST /public_api/v1/forensics/investigations/collections/triage`: Trigger triage collection.- `POST /public_api/v1/forensics/investigations/collections/triage/get_files`: Retrieve triage files.- `POST /public_api/v1/forensics/investigations/collections/triage/host_timeline`: Retrieve a host timeline from triage data.

****
- Details: 

**IAM Platform**
- Details: **Updated Paths**- `GET /platform/iam/v1/role`: Clarified the response description; 403 responses now include named examples for insufficient-permissions and Instance Administrator privilege-escalation errors.- `PUT /platform/iam/v1/scope/{entity_type}/{entity_id}`: Documented that `datasets_rows` is available only on XSIAM tenants with the feature explicitly enabled — contact your account team to enable it. When enabled, this field is mandatory in every scope edit request; omitting it returns a 400 error.**Updated Schemas**- `DatasetsRowsScope`: Clarified that dataset row-level scoping is an XSIAM-only feature. When enabled, this field is required in all scope edit requests.

****
- Details: 

**Integrations**
- Details: **New spec published**Cortex XSIAM Integrations API (`integrations-papi.yaml`) documents the XSOAR-derived integration and credential management endpoints available on the Cortex XSIAM platform.**Paths Added**- `POST /xsoar/public/v1/settings/integration/search`: Search configured integration instances.- `PUT /xsoar/public/v1/settings/integration`: Create or update an integration instance.- `DELETE /xsoar/public/v1/settings/integration/{instance_id}`: Delete an integration instance.- `POST /xsoar/public/v1/settings/integration/reset/{instance_id}`: Reset an integration instance.- `POST /xsoar/public/v1/settings/integration/fetch-history`: Retrieve fetch history for an integration instance.- `GET /xsoar/public/v1/settings/integration-commands`: List available integration commands.- `PUT /xsoar/public/v1/settings/credentials`: Create or update a credential.- `POST /xsoar/public/v1/settings/credentials`: Retrieve credentials.- `POST /xsoar/public/v1/settings/credentials/delete`: Delete a credential.

****
- Details: 

**Issues APIs**
- Details: **Updated Paths**- `POST /public_api/v1/issue/search`: Added `include_evidences` and `include_actions` boolean request fields to control whether evidence and action objects are included in search results. Added compliance filter fields: `xdm.compliance.standard_id`, `xdm.compliance.category_id`, `xdm.compliance.control_id`, `xdm.policy_id`, `asset_group_names`, and `asset_tags`.- `POST /public_api/v1/issue_exceptions/`: Clarified exception creation behavior.**Updated Schemas**- `CreateIssueException`: Corrected field definitions for creating issue exceptions.

****
- Details: 

**Managed Services**
- Details: **Spec reorganization**The Managed Services (MTH) endpoints moved from `managed-threat-detection-papi.yaml` to `managed-threat-detection-papi.json`. Existing operations are unchanged.**Paths Added**- `POST /public_api/v1/mth/child/get_all_reports`: Retrieve all reports for a child tenant.- `POST /public_api/v1/mth/child/get_reports_by_statuses`: Retrieve reports filtered by status.**Paths included**- `POST /public_api/v1/mth/child/add_comment`, `/get_comments`, `/get_reports_by_source_id`, `/get_reports_by_incident_id`, `/report/update/assign`, `/report/update/status`.

****
- Details: 

**Restore Distributions**
- Details: **New spec published**Restore Distributions Public API (`restore-distributions-papi.json`).**Paths Added**- `POST /public_api/v1/distributions/restore`: Restore a previously deleted agent installation package.

****
- Details: 

**Unified Rules**
- Details: **New spec published**Unified Rules API (`unified-rules-papi.json`) lets you manage linked Cloud Security and AppSec rule pairs through a single unified endpoint.**Paths Added**- `GET /public_api/appsec/v1/unified-rules`: Returns a paginated list of all unified rule pairs.- `POST /public_api/appsec/v1/unified-rules`: Creates a linked Cloud Security (CSPM) and AppSec rule pair in a single operation.- `GET /public_api/appsec/v1/unified-rules/{ruleId}`: Returns the full details of a specific unified rule pair, including both the linked AppSec and Cloud Security (CSPM) rule objects.- `PUT /public_api/appsec/v1/unified-rules/{ruleId}`: Updates one or both rules in a unified rule pair in a single request.- `DELETE /public_api/appsec/v1/unified-rules/{ruleId}`: Deletes both the AppSec and Cloud Security rules in a unified rule pair in a single operation.

****
- Details: 

**UVEM**
- Details: **Updated Paths**- `POST /vulnerability-management/v1/vulnerability-finding/search` and `POST /vulnerability-management/v1/vulnerability-finding/snapshot`: Corrected the documented paths to remove the trailing slash, matching live API behavior.- Documented the `CVSS_SEVERITY` and `EXPLOIT_LEVEL` filter values available on vulnerability finding searches.- Clarified the Bring Your Own Scanner (BYOS) import and job status endpoint descriptions.**Updated Schemas**- `FilterTriplet`: Renamed `field`, `operator`, and `value` to `SEARCH_FIELD`, `SEARCH_TYPE`, and `SEARCH_VALUE` to match the live API.- `FindingsSortObject`: Renamed `field` and `keyword` to `FIELD` and `ORDER` to match the live API.

****
- Details: 

**Vulnerability Intelligence**
- Details: No Changes in this release.

