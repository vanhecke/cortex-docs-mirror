DELETE /platform/iam/v1/role/{role_id} | Delete an existing role | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/identity-and-access-management-iam/roles.md
DELETE /platform/iam/v1/user-group/{group_id} | Delete an existing user group | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/identity-and-access-management-iam/user-groups.md
DELETE /platform/integration/v1/external-application/{application_type}/id/{application_id} | Delete an application | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/external-application-management/external-applications.md
DELETE /platform/notifications/v1/rule/{rule_uuid} | Delete an existing Alert Notification Rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/alert-notification-rules/alert-notification-rules.md
DELETE /public_api/appsec/v1/application/criteria/{criteriaId} | Delete a Criteria | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/criteria.md
DELETE /public_api/appsec/v1/application/{applicationId} | Delete an application | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/applications.md
DELETE /public_api/appsec/v1/application/{applicationId}/assets/overrides/{actionId} | Revert asset override action | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/applications.md
DELETE /public_api/appsec/v1/attestation/public-key/delete | Delete a public key | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/attestation-public-keys.md
DELETE /public_api/appsec/v1/data_source_instances/{id} | Delete an AppSec Data Source | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/data-sources.md
DELETE /public_api/appsec/v1/policies/exceptions/{id} | Delete a policy exception | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/policy-exceptions.md
DELETE /public_api/appsec/v1/policies/{policyId} | Delete an AppSec policy | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/policies.md
DELETE /public_api/appsec/v1/rules/{ruleId} | Delete an AppSec rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/rules.md
DELETE /public_api/appsec/v1/unified-rules/{ruleId} | Delete a unified rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/unified-rules/unified-rules.md
DELETE /public_api/uvm_public/v1/delete_policy/{id} | Delete Policy | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/vulnerability-management/vulnerability-management.md
DELETE /public_api/v1/cwp/policies/{id} | Delete a CWP Policy by ID (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-workload-protection/policies.md
DELETE /public_api/v1/cwp/registry_onboarding/instances/{connectorID} | Delete a registry connector | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-workload-protection/registry-onboarding.md
DELETE /public_api/v1/iam/user | Delete an SSO user | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/identity-and-access-management-iam/user.md
DELETE /public_api/v1/policy/{policy_id} | Delete Cloud Security Policy | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/policies/cloud-security-policies.md
DELETE /public_api/v1/rule/{id} | Delete Detection Rule | cloud-api, xdr-api | docs/cloud-api/detection-rules-management/detection-rules.md
DELETE /xsoar/public/v1/settings/integration/{instance_id} | Delete an integration instance by its ID | xsiam-api | docs/xsiam-api/integrations/integrations.md
GET /platform/iam/v1/api-key/{api_key_id} | Get API Key | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/identity-and-access-management-iam/api-keys.md
GET /platform/iam/v1/role | List all roles | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/identity-and-access-management-iam/roles.md
GET /platform/iam/v1/role/permission-config | List all permission configs | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/identity-and-access-management-iam/roles.md
GET /platform/iam/v1/scope/{entity_type}/{entity_id} | Retrieve an existing scope | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/identity-and-access-management-iam/scopes.md
GET /platform/iam/v1/user | List all users | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/identity-and-access-management-iam/user.md
GET /platform/iam/v1/user-group | List all user groups | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/identity-and-access-management-iam/user-groups.md
GET /platform/iam/v1/user/{user_email} | Get user | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/identity-and-access-management-iam/user.md
GET /platform/integration/v1/external-application | List all applications | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/external-application-management/external-applications.md
GET /platform/integration/v1/external-application/{application_type}/id/{application_id} | Get External Application details by ID | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/external-application-management/external-applications.md
GET /platform/notifications/v1/list-rules | List all rules | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/alert-notification-rules/alert-notification-rules.md
GET /platform/notifications/v1/rule/{rule_uuid} | Retrieve a specific alert notification rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/alert-notification-rules/alert-notification-rules.md
GET /public_api/appsec/v1/application | Get applications | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/applications.md
GET /public_api/appsec/v1/application/configuration | Get an application configuration | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/applications.md
GET /public_api/appsec/v1/application/criteria/all | Get all criteria | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/criteria.md
GET /public_api/appsec/v1/application/criteria/{criteriaId} | Get a Criteria by ID | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/criteria.md
GET /public_api/appsec/v1/application/csv-template | Download application import CSV template | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/applications.md
GET /public_api/appsec/v1/application/{applicationId} | Get an application | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/applications.md
GET /public_api/appsec/v1/application/{applicationId}/assets/addable | List addable assets | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/applications.md
GET /public_api/appsec/v1/application/{applicationId}/assets/overrides | List override actions | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/applications.md
GET /public_api/appsec/v1/application/{applicationId}/assets/removable | List removable assets | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/applications.md
GET /public_api/appsec/v1/attestation/public-key/get | Get a public key | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/attestation-public-keys.md
GET /public_api/appsec/v1/attestation/public-key/is-key-exist | Check whether a public key exists | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/attestation-public-keys.md
GET /public_api/appsec/v1/attestation/public-key/list | List public keys | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/attestation-public-keys.md
GET /public_api/appsec/v1/billing/contributors | Get Billing Contributors | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/billing.md
GET /public_api/appsec/v1/code-to-cloud/coverage | Get Code-to-Cloud Coverage Ratio | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/code-to-cloud-coverage.md
GET /public_api/appsec/v1/data_source_instances | Get all Data Sources | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/data-sources.md
GET /public_api/appsec/v1/data_source_instances/{id} | Get an AppSec Data Source | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/data-sources.md
GET /public_api/appsec/v1/issues/fix/{issueId}/fix_suggestion | Get Fix Suggestion | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/remediations.md
GET /public_api/appsec/v1/issues/fix/{remediationId} | Get Fix Status | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/remediations.md
GET /public_api/appsec/v1/package_explorer/packages/{name}/versions/{version} | Get Package Version Details | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/package-explorer.md
GET /public_api/appsec/v1/policies | List AppSec policies | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/policies.md
GET /public_api/appsec/v1/policies/exceptions | List all policy exceptions | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/policy-exceptions.md
GET /public_api/appsec/v1/policies/{policyId} | Get an AppSec policy | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/policies.md
GET /public_api/appsec/v1/repositories | Get repositories | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/repositories.md
GET /public_api/appsec/v1/repositories/{assetId} | Get a repository | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/repositories.md
GET /public_api/appsec/v1/repositories/{assetId}/branches | Get AppSec repository branches | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/repositories.md
GET /public_api/appsec/v1/repositories/{assetId}/scan-configuration | Get a repository scan configuration | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/repositories.md
GET /public_api/appsec/v1/rules | Get AppSec rules | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/rules.md
GET /public_api/appsec/v1/rules/rule-labels | Get AppSec rule labels | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/rules.md
GET /public_api/appsec/v1/rules/{ruleId} | Get an AppSec rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/rules.md
GET /public_api/appsec/v1/sbom/organization | Get all SBOMs for the specified organization | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/sbom-management.md
GET /public_api/appsec/v1/sbom/repository | Get an SBOM for the specified repository | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/sbom-management.md
GET /public_api/appsec/v1/scans/ci | Get AppSec CI scans | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/scan-management.md
GET /public_api/appsec/v1/scans/periodic | Get AppSec branch periodic scans | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/scan-management.md
GET /public_api/appsec/v1/scans/pr | Get AppSec Pull Request scans | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/scan-management.md
GET /public_api/appsec/v1/scans/unscanned-repositories | Get unscanned AppSec scan management repositories | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/scan-management.md
GET /public_api/appsec/v1/scans/{scanId}/findings | List AppSec scan findings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/scan-management.md
GET /public_api/appsec/v1/scans/{scanId}/issues | List AppSec scan issues | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/scan-management.md
GET /public_api/appsec/v1/unified-rules | List unified rules | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/unified-rules/unified-rules.md
GET /public_api/appsec/v1/unified-rules/{ruleId} | Get a unified rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/unified-rules/unified-rules.md
GET /public_api/ciem/v1/access/destination/{destination_uai} | Retrieve the identities that can access a destination resource | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-infrastructure-entitlement-management-ciem/ciem.md
GET /public_api/ciem/v1/access/granter/{granter_uai} | Retrieve the access conferred by a permission-granting entity | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-infrastructure-entitlement-management-ciem/ciem.md
GET /public_api/ciem/v1/access/source/{source_uai} | Retrieve the resources a source identity can access | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-infrastructure-entitlement-management-ciem/ciem.md
GET /public_api/ciem/v1/assets/{assetId}/least-privileged-access | Least Privilege Access suggestion for an asset | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-infrastructure-entitlement-management-ciem/ciem.md
GET /public_api/netscan/v1/scan/run | Get scan run status | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/netscan/vulnerability-network-scan-management.md
GET /public_api/netscan/v1/scan/run/{id} | Get scan run status by ID | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/netscan/vulnerability-network-scan-management.md
GET /public_api/uvem/v1/vulnerabilities | Get vulnerability details | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/vulnerability-intelligence/vulnerabilities.md
GET /public_api/uvm_public/v1/get_policy/{id} | Get Policy By ID | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/vulnerability-management/vulnerability-management.md
GET /public_api/v1/assets/enum/{field_name} | Get enum values of specified field | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/asset-inventory.md
GET /public_api/v1/assets/schema | Get schema of asset inventory | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/asset-inventory.md
GET /public_api/v1/assets/{assetID}/sbom | Get the SBOM of the specified asset | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-workload-protection/sbom.md
GET /public_api/v1/assets/{id} | Get asset by ID | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/asset-inventory.md
GET /public_api/v1/assets/{id}/raw_fields | Get raw fields of asset by ID | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/asset-inventory.md
GET /public_api/v1/brokers/ | List registered Broker VMs | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/brokers.md
GET /public_api/v1/brokers/action_status/{action_id}/ | Poll the status of an asynchronous broker action | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/actions.md
GET /public_api/v1/brokers/images/ | Get a signed URL for a Broker VM install image | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/install-images.md
GET /public_api/v1/brokers/{device_id}/applets/{applet_name}/ | Get an applet's configuration and status | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/applets.md
GET /public_api/v1/brokers/{device_id}/logs/download/ | Download the most recent log bundle for a broker | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/remote-log-bundle.md
GET /public_api/v1/brokers/{device_id}/logs/status/ | Poll the status of a log-bundle request | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/remote-log-bundle.md
GET /public_api/v1/case/artifacts/{case-id} | Retrieve Case Artifacts by Case ID | agentix-api | docs/agentix-api/cortex-agentix/cases.md
GET /public_api/v1/case/artifacts/{case-id}/ | Retrieve case artifacts | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cases-apis/cases.md
GET /public_api/v1/case/schema | Get cases schema | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cases-apis/cases.md
GET /public_api/v1/clcs/get_connected_devices | List connected NGFW devices | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/logging-and-collection-service-management/clcs-management.md
GET /public_api/v1/cli/releases/version | Get the latest version of the Cortex CLI. | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/cortex-cli.md
GET /public_api/v1/cwp/policies | Get CWP Policies (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-workload-protection/policies.md
GET /public_api/v1/cwp/policies/{id} | Get a CWP Policy by ID (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-workload-protection/policies.md
GET /public_api/v1/cwp/registry_onboarding/instances/{connectorID} | Get a registry connector | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-workload-protection/registry-onboarding.md
GET /public_api/v1/healthcheck | System Health Check | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/system-management.md
GET /public_api/v1/policy/{policy_id} | Get Cloud Security Policy | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/policies/cloud-security-policies.md
GET /public_api/v1/rule/{id} | Get Rule By Id | cloud-api, xdr-api | docs/cloud-api/detection-rules-management/detection-rules.md
GET /public_api/v2/cwp/policies | Get CWP Policies (v2) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-workload-protection/policies.md
GET /public_api/v2/cwp/policies/{id} | Get a CWP Policy by ID (v2) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-workload-protection/policies.md
GET /public_api/vulnerability-management/v1/external-scans/assets/jobs/{job_id} | Poll the status of a BYOS import job | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/vulnerability-management/bring-your-own-scanner.md
GET /xsoar/public/v1/settings/integration-commands | Get all integrations | xsiam-api | docs/xsiam-api/integrations/integrations.md
PATCH /platform/iam/v1/user-group/{group_id} | Edit an existing user group | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/identity-and-access-management-iam/user-groups.md
PATCH /platform/iam/v1/user/{user_email} | Edit an existing user | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/identity-and-access-management-iam/user.md
PATCH /platform/notifications/v1/update-rule-status/{rule_uuid} | Edit the status of an existing Alert Notification Rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/alert-notification-rules/alert-notification-rules.md
PATCH /public_api/appsec/v1/policies/exceptions/{id} | Update a policy exception | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/policy-exceptions.md
PATCH /public_api/appsec/v1/rules/{ruleId} | Update an AppSec rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/rules.md
PATCH /public_api/v1/policy/{policy_id} | Update Cloud Security Policy | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/policies/cloud-security-policies.md
PATCH /public_api/v1/rule/{id} | Update Detection Rule | cloud-api, xdr-api | docs/cloud-api/detection-rules-management/detection-rules.md
POST /platform/cloud-consumption/v1/details/ | Consumption details grid | xsiam-api, cloud-api | docs/xsiam-api/cloud-consumption-dashboard/cloud-consumption-dashboard.md
POST /platform/cloud-consumption/v1/over-time/ | Consumption over time (line chart) | xsiam-api, cloud-api | docs/xsiam-api/cloud-consumption-dashboard/cloud-consumption-dashboard.md
POST /platform/cloud-consumption/v1/per-asset-type/ | Consumption per asset type | xsiam-api, cloud-api | docs/xsiam-api/cloud-consumption-dashboard/cloud-consumption-dashboard.md
POST /platform/iam/v1/role | Create a new role | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/identity-and-access-management-iam/roles.md
POST /platform/iam/v1/user-group | Create a new user group | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/identity-and-access-management-iam/user-groups.md
POST /platform/integration/v1/external-application | Create a new application | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/external-application-management/external-applications.md
POST /platform/notifications/v1/rule | Create a new rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/alert-notification-rules/alert-notification-rules.md
POST /public_api/appsec/v1/application | Create an application | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/applications.md
POST /public_api/appsec/v1/application/criteria | Create a Criteria | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/criteria.md
POST /public_api/appsec/v1/application/import | Bulk import applications from CSV | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/applications.md
POST /public_api/appsec/v1/application/{applicationId}/assets/override | Add or remove assets | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/applications.md
POST /public_api/appsec/v1/attestation/pipelines-with-signing | List pipelines that perform signing | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/attestation-pipelines.md
POST /public_api/appsec/v1/attestation/public-key/add | Add a public key | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/attestation-public-keys.md
POST /public_api/appsec/v1/attestation/public-key/is-key-type-supported | Check whether a key type is supported | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/attestation-public-keys.md
POST /public_api/appsec/v1/attestation/public-key/update | Update a public key | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/attestation-public-keys.md
POST /public_api/appsec/v1/attestation/verify-keys-for-pipeline | List keys that verify a pipeline | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/attestation-pipelines.md
POST /public_api/appsec/v1/collectors/{collectorId} | 3rd Party AppSec Collector | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/data-sources.md
POST /public_api/appsec/v1/data_source_instances | Create AppSec Data Sources | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/data-sources.md
POST /public_api/appsec/v1/issues/fix/trigger_fix_pull_request | Trigger Fix Pull Request | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/remediations.md
POST /public_api/appsec/v1/policies | Create an AppSec policy | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/policies.md
POST /public_api/appsec/v1/policies/exceptions | Create a policy exception | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/policy-exceptions.md
POST /public_api/appsec/v1/policies/exceptions/{id}/status | Approve or reject a policy exception | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/policy-exceptions.md
POST /public_api/appsec/v1/rules | Create an AppSec rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/rules.md
POST /public_api/appsec/v1/rules/validate | Create an AppSec rule validation | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/rules.md
POST /public_api/appsec/v1/scan/repository/{repositoryId} | Rerun a repository scan | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/scan-management.md
POST /public_api/appsec/v1/unified-rules | Create a unified rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/unified-rules/unified-rules.md
POST /public_api/netscan/v1/scan/definition | Create a scan definition | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/netscan/vulnerability-network-scan-management.md
POST /public_api/netscan/v1/scan/run | Launch a scan run | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/netscan/vulnerability-network-scan-management.md
POST /public_api/netscan/v1/scan/run/{id} | Launch a scan run by definition ID | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/netscan/vulnerability-network-scan-management.md
POST /public_api/netscan/v1/scan/run/{id}/command | Send a command to a running scan | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/netscan/vulnerability-network-scan-management.md
POST /public_api/uvem/v1/get_affected_software | Get affected software | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/vulnerability-intelligence/affected-software.md
POST /public_api/uvem/v1/get_vulnerabilities | Get list of vulnerabilities | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/vulnerability-intelligence/vulnerabilities.md
POST /public_api/uvm_public/v1/create_policy | Create Policy Public | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/vulnerability-management/vulnerability-management.md
POST /public_api/uvm_public/v1/list_policies | Get Policies List | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/vulnerability-management/vulnerability-management.md
POST /public_api/v1/abioc/override | Override analytics rule severities | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/analytics-rules-abiocs.md
POST /public_api/v1/actions/file_retrieval_details | File Retrieval Details | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/response-action.md
POST /public_api/v1/actions/get_action_status | Get Action Status | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/response-action.md
POST /public_api/v1/alerts/insert_parsed_alerts/ | Insert parsed alerts | agentix-api | docs/agentix-api/cortex-agentix/issues.md
POST /public_api/v1/api_keys/delete | Delete API Keys | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/api-keys.md
POST /public_api/v1/api_keys/generate | Generate an API Key | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/api-keys.md
POST /public_api/v1/api_keys/get_api_keys | Get existing API Keys | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/api-keys.md
POST /public_api/v1/asm_management/get_attributed_organizations | Get attributed organizations | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/attack-surface-management.md
POST /public_api/v1/asm_management/remove_asm_data | Remove Assets | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/attack-surface-management.md
POST /public_api/v1/asm_management/upload_asm_data | Upload assets to the inventory | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/attack-surface-management.md
POST /public_api/v1/asset-groups | Get all or filtered asset groups | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/asset-groups.md
POST /public_api/v1/asset-groups/create | Create an Asset Group | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/asset-groups.md
POST /public_api/v1/asset-groups/delete/{group_id} | Delete an Asset Group | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/asset-groups.md
POST /public_api/v1/asset-groups/update/{group_id} | Update an Asset Group | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/asset-groups.md
POST /public_api/v1/assets | Get all or filtered assets | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/asset-inventory.md
POST /public_api/v1/assets/bulk_update_vulnerability_tests | Bulk Update Vulnerability Tests | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/attack-surface-management.md
POST /public_api/v1/assets/get_asset_internet_exposure | Get Internet Exposure | xsiam-api | docs/xsiam-api/cortex-platform/attack-surface-management.md
POST /public_api/v1/assets/get_assets_internet_exposure | Get all Internet Exposures | xsiam-api | docs/xsiam-api/cortex-platform/attack-surface-management.md
POST /public_api/v1/assets/get_external_ip_address_range | Get External IP Address Range | xsiam-api | docs/xsiam-api/cortex-platform/attack-surface-management.md
POST /public_api/v1/assets/get_external_ip_address_ranges | Get all External IP Address Ranges | xsiam-api | docs/xsiam-api/cortex-platform/attack-surface-management.md
POST /public_api/v1/assets/get_external_service | Get External Service | xsiam-api, cloud-api | docs/xsiam-api/cortex-platform/attack-surface-management.md
POST /public_api/v1/assets/get_external_services | Get All Services | xsiam-api, cloud-api | docs/xsiam-api/cortex-platform/attack-surface-management.md
POST /public_api/v1/assets/get_external_website | Get Website Details | xsiam-api | docs/xsiam-api/cortex-platform/attack-surface-management.md
POST /public_api/v1/assets/get_external_websites | Get all Websites | xsiam-api | docs/xsiam-api/cortex-platform/attack-surface-management.md
POST /public_api/v1/assets/get_external_websites/last_external_assessment | Get Websites Last Assessment | xsiam-api | docs/xsiam-api/cortex-platform/attack-surface-management.md
POST /public_api/v1/assets/get_vulnerability_tests | Get vulnerability tests | xsiam-api, cloud-api | docs/xsiam-api/cortex-platform/attack-surface-management.md
POST /public_api/v1/audits/agents_reports | Get Audit Agent Report | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/audit-log.md
POST /public_api/v1/audits/management_logs | Get Audit Management Log | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/audit-log.md
POST /public_api/v1/auth/reset-initial-password | Replace the factory-default admin password | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-on-appliance/auth-bootstrap.md
POST /public_api/v1/auth/token | Obtain a 10-minute Bearer token | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-on-appliance/auth-bootstrap.md
POST /public_api/v1/authentication-settings/create | Create authentication settings for IdP SSO or metadata URL | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/authentication-settings.md
POST /public_api/v1/authentication-settings/delete | Delete authentication settings by domain | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/authentication-settings.md
POST /public_api/v1/authentication-settings/get/metadata | Get IdP metadata | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/authentication-settings.md
POST /public_api/v1/authentication-settings/get/settings | Get authentication settings for all configured domains | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/authentication-settings.md
POST /public_api/v1/authentication-settings/update | Update authentication settings | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/authentication-settings.md
POST /public_api/v1/bioc/delete | Delete BIOCs | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/biocs.md
POST /public_api/v1/bioc/get | Get BIOCs | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/biocs.md
POST /public_api/v1/bioc/insert | Insert or update BIOCs | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/biocs.md
POST /public_api/v1/brokers/registration_token/ | Generate a Broker VM registration token | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/brokers.md
POST /public_api/v1/brokers/{device_id}/ | Edit a Broker VM | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/brokers.md
POST /public_api/v1/brokers/{device_id}/applets/network_mapper/scan_now/ | Trigger an immediate Network Mapper scan | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/applets.md
POST /public_api/v1/brokers/{device_id}/applets/wec/wef_cert/ | Download the WEC/WEF client certificate as a PFX archive | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/applets.md
POST /public_api/v1/brokers/{device_id}/applets/{applet_name}/activate/ | Activate an applet with a configuration | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/applets.md
POST /public_api/v1/brokers/{device_id}/applets/{applet_name}/config/ | Edit an applet's configuration | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/applets.md
POST /public_api/v1/brokers/{device_id}/applets/{applet_name}/deactivate/ | Deactivate an applet | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/applets.md
POST /public_api/v1/brokers/{device_id}/delete/ | Remove a Broker VM from the tenant | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/brokers.md
POST /public_api/v1/brokers/{device_id}/logs/generate/ | Request asynchronous log-bundle collection from a broker | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/remote-log-bundle.md
POST /public_api/v1/brokers/{device_id}/os_update/ | Trigger an on-demand OS update on a Broker VM | cloud-api | docs/cloud-api/broker-vm-tenant-side/brokers.md
POST /public_api/v1/brokers/{device_id}/reboot/ | Reboot a Broker VM | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/brokers.md
POST /public_api/v1/brokers/{device_id}/shutdown/ | Shut down a Broker VM | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/brokers.md
POST /public_api/v1/brokers/{device_id}/upgrade/ | Upgrade a Broker VM to the latest available version | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-tenant-side/brokers.md
POST /public_api/v1/case/search | Retrieve cases based on filters | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cases-apis/cases.md
POST /public_api/v1/case/timeline/{case-id}/ | Retrieve case timeline records | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cases-apis/cases.md
POST /public_api/v1/case/timeline/{case-id}/add_record/ | Add a case timeline record | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cases-apis/cases.md
POST /public_api/v1/case/update/{case-id} | Update existing case | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cases-apis/cases.md
POST /public_api/v1/clcs/disconnect_devices | Disconnect NGFW devices from CLCS | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/logging-and-collection-service-management/clcs-management.md
POST /public_api/v1/cloud_onboarding/bulk_clear_account_scan_config | Clear the scan config of multiple cloud accounts | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/cloud-account-management.md
POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config | Set the scan config of multiple cloud accounts | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/cloud-account-management.md
POST /public_api/v1/cloud_onboarding/create_custom_connector | Manually connect a cloud instance | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/manual-onboarding.md
POST /public_api/v1/cloud_onboarding/create_instance | Create a manually provisioned cloud integration instance | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/manual-onboarding.md
POST /public_api/v1/cloud_onboarding/create_instance_template | Create a cloud onboarding integration template | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/cloud-instance-management.md
POST /public_api/v1/cloud_onboarding/create_outpost_template | Create an outpost template | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/outpost-management.md
POST /public_api/v1/cloud_onboarding/delete_instance | Delete the specified cloud instances | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/cloud-instance-management.md
POST /public_api/v1/cloud_onboarding/delete_instance_template | Delete the specified integration instance template | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/manual-onboarding.md
POST /public_api/v1/cloud_onboarding/edit_custom_connector | Apply a pending edit to a manually connected cloud instance | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/manual-onboarding.md
POST /public_api/v1/cloud_onboarding/edit_instance | Edit a cloud instance | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/cloud-instance-management.md
POST /public_api/v1/cloud_onboarding/edit_manual_instance | Edit a manually provisioned cloud integration instance | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/manual-onboarding.md
POST /public_api/v1/cloud_onboarding/edit_outpost | Edit an outpost | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/outpost-management.md
POST /public_api/v1/cloud_onboarding/enable_disable_account | Enable or disable cloud accounts | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/cloud-account-management.md
POST /public_api/v1/cloud_onboarding/enable_disable_instance | Enable or disable cloud instances | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/cloud-instance-management.md
POST /public_api/v1/cloud_onboarding/get_account_scan_config | Get the scan config of a cloud account | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/cloud-account-management.md
POST /public_api/v1/cloud_onboarding/get_accounts | Get accounts in the specified cloud instances | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/cloud-account-management.md
POST /public_api/v1/cloud_onboarding/get_azure_approved_tenants | Get approved Azure tenants | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/general.md
POST /public_api/v1/cloud_onboarding/get_custom_connector_fields | Get the fields required to apply a pending edit | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/manual-onboarding.md
POST /public_api/v1/cloud_onboarding/get_custom_template_fields | Get the fields required to connect a deployed template | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/manual-onboarding.md
POST /public_api/v1/cloud_onboarding/get_edit_instance_details | Get the specified integration instance edit details | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/manual-onboarding.md
POST /public_api/v1/cloud_onboarding/get_identifiers | Get identifier roles for cloud instance | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/cloud-instance-management.md
POST /public_api/v1/cloud_onboarding/get_instance_details | Get cloud instance details | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/cloud-instance-management.md
POST /public_api/v1/cloud_onboarding/get_instances | Get all or filtered cloud instances | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/cloud-instance-management.md
POST /public_api/v1/cloud_onboarding/get_manual_connector_identifiers | Get identifiers for manual integration instance provisioning | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/manual-onboarding.md
POST /public_api/v1/cloud_onboarding/get_outposts | Get all or filtered outposts | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/outpost-management.md
POST /public_api/v1/cloud_onboarding/list_regions | Get available regions for a CSP | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/general.md
POST /public_api/v1/cloud_onboarding/manual_update_and_resolve | Mark a manual connector as updated/resolved | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/manual-onboarding.md
POST /public_api/v1/cloud_onboarding/resolve_connector_security_capabilities | Resolve the relevant additional security capabilities for a connector | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-onboarding/manual-onboarding.md
POST /public_api/v1/compliance/add_assessment_profile | Add assessment profile | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/assessment-profiles.md
POST /public_api/v1/compliance/add_control | Add new control (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/controls.md
POST /public_api/v1/compliance/add_rules_to_control | Add compliance rules to a compliance control | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/rules.md
POST /public_api/v1/compliance/add_standard | Add new standard (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/standards.md
POST /public_api/v1/compliance/delete_assessment_profile | Delete assessment profile | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/assessment-profiles.md
POST /public_api/v1/compliance/delete_control | Delete control (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/controls.md
POST /public_api/v1/compliance/delete_rules_from_control | Delete rules from control | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/rules.md
POST /public_api/v1/compliance/delete_standard | Delete standard (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/standards.md
POST /public_api/v1/compliance/edit_assessment_profile | Edit assessment profile | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/assessment-profiles.md
POST /public_api/v1/compliance/edit_control | Edit existing control (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/controls.md
POST /public_api/v1/compliance/edit_standard | Edit existing standard (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/standards.md
POST /public_api/v1/compliance/get_assessment_profile | Get assessment profile by ID | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/assessment-profiles.md
POST /public_api/v1/compliance/get_assessment_profiles | Get assessment profiles | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/assessment-profiles.md
POST /public_api/v1/compliance/get_assessment_results | Get assessment profile results | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/assessment-results.md
POST /public_api/v1/compliance/get_asset | Get asset compliance results | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/asset-compliance/control-findings.md
POST /public_api/v1/compliance/get_assets | Get compliance assets | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/compliance-assets.md
POST /public_api/v1/compliance/get_control | Get compliance control by ID (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/controls.md
POST /public_api/v1/compliance/get_control_by_revision | Get control by revision (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/controls.md
POST /public_api/v1/compliance/get_control_categories_and_subcategories | Get categories and subcategories (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/categories.md
POST /public_api/v1/compliance/get_control_failed_results | Get control failed results | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/results.md
POST /public_api/v1/compliance/get_controls | Get compliance controls (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/controls.md
POST /public_api/v1/compliance/get_reports | Get compliance reports | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/reports.md
POST /public_api/v1/compliance/get_rule_failed_results | Get rule failed results | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/results.md
POST /public_api/v1/compliance/get_standard | Get single standard by ID (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/standards.md
POST /public_api/v1/compliance/get_standards | Get compliance standards (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/standards.md
POST /public_api/v1/compliance/reports/generate-download-url | Generate a download link for a compliance report | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/compliance-controls/reports.md
POST /public_api/v1/configurations/agent/action_center_expiration | Retrieve action center expiration settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/action_center_expiration/set | Update action center expiration settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/advanced_analysis | Retrieve advanced analysis settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/advanced_analysis/set | Update advanced analysis settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/agent_status | Retrieve agent status configurations | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/agent_status/set | Update the Agent license revocation and deletion period. | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/auto_upgrade | Retrieve agent auto-upgrade settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/auto_upgrade/set | Update agent auto-upgrade settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/content_management | Retrieve content management settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/content_management/set | Update content management settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/cortex_xdr_log_collection | Retrieve log collection settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/cortex_xdr_log_collection/set | Update log collection settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/critical_environment_versions | Retrieve critical environment versions settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/critical_environment_versions/set | Update critical environment versions settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/endpoint_administration_cleanup | Retrieve endpoint administration cleanup settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/endpoint_administration_cleanup/set | Update endpoint administration cleanup settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/informative_btp_issues | Retrieve informative BTP issues settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/informative_btp_issues/set | Update informative BTP issues settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/wildfire_analysis | Retrieve WildFire analysis settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/configurations/agent/wildfire_analysis/set | Update WildFire analysis settings | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/correlations/delete | Delete Correlation Rules | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/correlation-rules.md
POST /public_api/v1/correlations/get | Get Correlation Rules | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/correlation-rules.md
POST /public_api/v1/correlations/insert | Insert or update Correlation Rules | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/correlation-rules.md
POST /public_api/v1/cwp/policies | Add CWP Policies (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-workload-protection/policies.md
POST /public_api/v1/cwp/registry_onboarding/instances | Create a registry connector | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-workload-protection/registry-onboarding.md
POST /public_api/v1/dashboards/delete | Delete dashboards | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/dashboards.md
POST /public_api/v1/dashboards/get | Get dashboards | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/dashboards.md
POST /public_api/v1/dashboards/insert | Insert or update dashboards | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/dashboards.md
POST /public_api/v1/data-security/data-patterns | Get data pattern inventory | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/data-security-posture-management/data-security-posture-management-apis.md
POST /public_api/v1/data-security/objects/fields | Get field inventory details | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/data-security-posture-management/data-security-posture-management-apis.md
POST /public_api/v1/data-security/objects/files | Get file inventory details | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/data-security-posture-management/data-security-posture-management-apis.md
POST /public_api/v1/dataset/define_dataset | Define an XQL user dataset | xsiam-api, cloud-api | docs/xsiam-api/cortex-platform/xql-user-datasets.md
POST /public_api/v1/dataset/delete_dataset | Delete an XQL user dataset | xsiam-api, cloud-api | docs/xsiam-api/cortex-platform/xql-user-datasets.md
POST /public_api/v1/dataset/get_created_datasets | Get created XQL user datasets | xsiam-api, cloud-api | docs/xsiam-api/cortex-platform/xql-user-datasets.md
POST /public_api/v1/device_control/get_violations | Get Violations | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/disable_injection_prevention_rules/add | Add Disable Injection and Prevention rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/disable-injection-and-prevention-rules/disable-injection-and-prevention-rules-public-api.md
POST /public_api/v1/disable_injection_prevention_rules/disable | Disable Disable Injection and Prevention Rules | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/disable-injection-and-prevention-rules/disable-injection-and-prevention-rules-public-api.md
POST /public_api/v1/disable_injection_prevention_rules/fetch | Get Disable Injection and Prevention rules | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/disable-injection-and-prevention-rules/disable-injection-and-prevention-rules-public-api.md
POST /public_api/v1/disable_prevention/add | Add Disable Prevention Rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/disable-prevention-rule/disable-prevention-rule-public-apis.md
POST /public_api/v1/disable_prevention/delete | Delete Disable Prevention Rules | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/disable-prevention-rule/disable-prevention-rule-public-apis.md
POST /public_api/v1/disable_prevention/edit | Edit Disable Prevention Rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/disable-prevention-rule/disable-prevention-rule-public-apis.md
POST /public_api/v1/disable_prevention/fetch | Get Disable Prevention Rules | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/disable-prevention-rule/disable-prevention-rule-public-apis.md
POST /public_api/v1/disable_prevention/get_modules | Get Disable Prevention Modules | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/disable-prevention-rule/disable-prevention-rule-public-apis.md
POST /public_api/v1/distributions/create | Create a distribution | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/distributions/delete | Delete agent installation packages | xsiam-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/distributions/get_dist_url | Get Distribution URL | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/distributions/get_distributions | Get Distributions | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/distributions/get_status | Get Distribution status | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/distributions/get_versions | Get Distribution version | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/distributions/restore | Restore a deleted agent installation package | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/restore-distributions/restore-distributions.md
POST /public_api/v1/endpoints/abort_scan | Cancel Scan Endpoints | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/response-action.md
POST /public_api/v1/endpoints/abort_yara_scan/ | Abort a YARA scan | xsiam-api, xdr-api | docs/xsiam-api/yara-rules-and-scans/yara-rules/yara-scans.md
POST /public_api/v1/endpoints/delete | Delete Endpoints | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/endpoints/downgrade | Downgrade Agents | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/endpoints/file_retrieval | Retrieve File | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/response-action.md
POST /public_api/v1/endpoints/get_endpoint | Get Endpoint | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/endpoints/get_endpoints | Get all Endpoints | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/endpoints/get_policy | Get Policy | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/endpoints/get_profiles | Get endpoint security profiles | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/endpoints/isolate | Isolate Endpoints | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/response-action.md
POST /public_api/v1/endpoints/quarantine | Quarantine Files | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/response-action.md
POST /public_api/v1/endpoints/restore | Restore File | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/response-action.md
POST /public_api/v1/endpoints/scan | Scan Endpoints | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/response-action.md
POST /public_api/v1/endpoints/start_yara_scan/ | Start a YARA scan | xsiam-api, xdr-api | docs/xsiam-api/yara-rules-and-scans/yara-rules/yara-scans.md
POST /public_api/v1/endpoints/unisolate | Unisolate Endpoints | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/response-action.md
POST /public_api/v1/endpoints/update_agent_name | Set an Endpoint Alias | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/endpoints/upgrade | Upgrade Agents | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/entries/get | Get War Room entries | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cases-apis/cases.md
POST /public_api/v1/entries/insert | Add War Room entries | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cases-apis/cases.md
POST /public_api/v1/forensics/investigations | List forensic investigations | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/forensics/forensics.md
POST /public_api/v1/forensics/investigations/collections | List collections in an investigation | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/forensics/forensics.md
POST /public_api/v1/forensics/investigations/collections/get_data | Get artifact data rows from a collection | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/forensics/forensics.md
POST /public_api/v1/forensics/investigations/collections/hunt | List results of a hunt search | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/forensics/forensics.md
POST /public_api/v1/forensics/investigations/collections/triage | List triage results for an agent | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/forensics/forensics.md
POST /public_api/v1/forensics/investigations/collections/triage/get_files | List files collected by a triage artifact | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/forensics/forensics.md
POST /public_api/v1/forensics/investigations/collections/triage/host_timeline | Get host timeline rows for an agent | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/forensics/forensics.md
POST /public_api/v1/get_attack_surface_rules | Get all Attack Surface Rules | xsiam-api | docs/xsiam-api/cortex-platform/attack-surface-management.md
POST /public_api/v1/get_risk_score | Get Risk Score | xsiam-api, cloud-api | docs/xsiam-api/cortex-platform/system-management.md
POST /public_api/v1/get_risky_hosts | Get Risky Hosts | xsiam-api, cloud-api | docs/xsiam-api/cortex-platform/system-management.md
POST /public_api/v1/get_risky_users | Get Risky Users | xsiam-api, cloud-api | docs/xsiam-api/cortex-platform/system-management.md
POST /public_api/v1/get_triage_presets | Get triage presets | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/response-action.md
POST /public_api/v1/hash_exceptions/allowlist | Allow List Files | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/response-action.md
POST /public_api/v1/hash_exceptions/blocklist | Block List Files | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/response-action.md
POST /public_api/v1/iam/user | Create an SSO user | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/identity-and-access-management-iam/user.md
POST /public_api/v1/indicators/delete | Delete Indicators (IOCs) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/iocs.md
POST /public_api/v1/indicators/get | Get Indicators (IOCs) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/iocs.md
POST /public_api/v1/indicators/insert | Insert or update IOCs | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/iocs.md
POST /public_api/v1/indicators/insert_csv | Insert Simple Indicators, CSV | xsiam-api, xdr-api | docs/xsiam-api/cortex-platform/iocs.md
POST /public_api/v1/indicators/insert_jsons | Insert Simple Indicators, JSON | xsiam-api, xdr-api | docs/xsiam-api/cortex-platform/iocs.md
POST /public_api/v1/integrations/syslog/create | Create a syslog integration | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/syslog-servers.md
POST /public_api/v1/integrations/syslog/delete | Delete all or filtered syslog integrations | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/syslog-servers.md
POST /public_api/v1/integrations/syslog/get | Get all or filtered syslog servers | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/syslog-servers.md
POST /public_api/v1/integrations/syslog/test | Test syslog integration | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/syslog-servers.md
POST /public_api/v1/integrations/syslog/update | Update a syslog integration | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/syslog-servers.md
POST /public_api/v1/issue | Create a new issue | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/issues-apis/issues.md
POST /public_api/v1/issue/exclusion_rules/add/ | Add an issue exclusion rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/issues-apis/issues.md
POST /public_api/v1/issue/exclusion_rules/delete/ | Delete an issue exclusion rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/issues-apis/issues.md
POST /public_api/v1/issue/exclusion_rules/edit/ | Edit an issue exclusion rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/issues-apis/issues.md
POST /public_api/v1/issue/exclusion_rules/search/ | Retrieve issue exclusion rules based on filters | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/issues-apis/issues.md
POST /public_api/v1/issue/schema/ | Retrieve issue schema | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/issues-apis/issues.md
POST /public_api/v1/issue/search | Retrieve issues based on filters | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/issues-apis/issues.md
POST /public_api/v1/issue/{issue-id} | Update existing issue | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/issues-apis/issues.md
POST /public_api/v1/issue_exceptions/ | Create a new issue exception | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/issues-apis/issues.md
POST /public_api/v1/issue_exceptions/disable/ | Disable an issue exception | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/issues-apis/issues.md
POST /public_api/v1/issue_exceptions/search/ | Retrieve issue exceptions based on filters | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/issues-apis/issues.md
POST /public_api/v1/legacy_exceptions/add | Add Legacy Exception Rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/legacy_exceptions/delete | Delete Legacy Exception Rules | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/legacy_exceptions/edit | Edit Legacy Exception Rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/legacy_exceptions/fetch | Fetch Legacy Exception Rules | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/legacy_exceptions/get_modules | Get Legacy Exceptions Modules | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/logs | Stream the on-appliance log bundle | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-on-appliance/local-log-bundle.md
POST /public_api/v1/mth/child/add_comment | Add a comment to an MTH/MDR report | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/managed-services/comments.md
POST /public_api/v1/mth/child/get_all_reports | Get all MTH/MDR reports | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/managed-services/reports.md
POST /public_api/v1/mth/child/get_comments | Get comments for MTH/MDR reports | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/managed-services/comments.md
POST /public_api/v1/mth/child/get_reports_by_incident_id | Get reports by incident ID | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/managed-services/reports.md
POST /public_api/v1/mth/child/get_reports_by_source_id | Get reports by source ID | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/managed-services/reports.md
POST /public_api/v1/mth/child/get_reports_by_statuses | Get reports by statuses | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/managed-services/reports.md
POST /public_api/v1/mth/child/report/update/assign | Update report assignment | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/managed-services/assignment.md
POST /public_api/v1/mth/child/report/update/status | Update report status | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/managed-services/status.md
POST /public_api/v1/network/interface | Configure (or disable) a physical network interface | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-on-appliance/network-configuration.md
POST /public_api/v1/network/internal_subnet | Set the Docker internal subnet | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-on-appliance/network-configuration.md
POST /public_api/v1/network/ntp | Replace the configured NTP servers | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-on-appliance/network-configuration.md
POST /public_api/v1/network/proxy | Configure the outbound HTTP/SOCKS proxy | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-on-appliance/network-configuration.md
POST /public_api/v1/network/ssl_certificate | Install a custom SSL serving certificate | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-on-appliance/network-configuration.md
POST /public_api/v1/network/trusted_ca | Install a custom trusted CA bundle | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-on-appliance/network-configuration.md
POST /public_api/v1/object/change_ownership | Change the owner of an object | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/identity-and-access-management-iam/objects.md
POST /public_api/v1/object/get_access | Get the access settings of an object | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/identity-and-access-management-iam/objects.md
POST /public_api/v1/object/set_general_access | Set the general access of an object | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/identity-and-access-management-iam/objects.md
POST /public_api/v1/object/update_access_entries | Grant, change, or revoke access to an object | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/identity-and-access-management-iam/objects.md
POST /public_api/v1/playbooks/delete | Delete a playbook | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/playbooks.md
POST /public_api/v1/playbooks/get | Get a playbook | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/playbooks.md
POST /public_api/v1/playbooks/insert | Insert or update playbooks | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/playbooks.md
POST /public_api/v1/policies/prevention/edit | Edit prevention policy rules | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/policy | Create Cloud Security Policy | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/policies/cloud-security-policies.md
POST /public_api/v1/policy/search | List Cloud Security Policies | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/policies/cloud-security-policies.md
POST /public_api/v1/profiles/add_signer_cn_to_allowlist | Add Signer CN to Allowlist | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/profiles/prevention/add | Add Prevention Profile | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/profiles/prevention/edit | Edit Prevention Profile | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/profiles/prevention/get_modules | Get Prevention Profile Modules | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/quarantine/status | Get Quarantine Status | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/response-action.md
POST /public_api/v1/rbac/get_roles | Get Roles | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/system-management.md
POST /public_api/v1/rbac/get_user_group | Get User Groups | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/system-management.md
POST /public_api/v1/rbac/get_users | Get Users | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/system-management.md
POST /public_api/v1/rbac/set_user_role | Set a User Role | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/system-management.md
POST /public_api/v1/register | Activate the broker against the Cortex tenant | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/broker-vm-on-appliance/registration.md
POST /public_api/v1/rule | Create Detection Rule | cloud-api, xdr-api | docs/cloud-api/detection-rules-management/detection-rules.md
POST /public_api/v1/rule/search | Get Detection Rules | cloud-api, xdr-api | docs/cloud-api/detection-rules-management/detection-rules.md
POST /public_api/v1/scheduled_queries/delete | Delete a scheduled query | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/scheduled-queries.md
POST /public_api/v1/scheduled_queries/insert | Insert or update scheduled queries | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/scheduled-queries.md
POST /public_api/v1/scheduled_queries/list | Get scheduled queries | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/scheduled-queries.md
POST /public_api/v1/scripts/delete | Delete a script | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/scripts.md
POST /public_api/v1/scripts/get | Get a script | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/scripts.md
POST /public_api/v1/scripts/get_script_code | Get Script Code | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/script-execution.md
POST /public_api/v1/scripts/get_script_execution_results | Get Script Execution Results | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/script-execution.md
POST /public_api/v1/scripts/get_script_execution_results_files | Get Script Execution Result Files | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/script-execution.md
POST /public_api/v1/scripts/get_script_execution_status | Get Script Execution Status | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/script-execution.md
POST /public_api/v1/scripts/get_script_metadata | Get Script Metadata | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/script-execution.md
POST /public_api/v1/scripts/get_scripts | Get Scripts | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/script-execution.md
POST /public_api/v1/scripts/insert | Insert or update a script | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/scripts.md
POST /public_api/v1/scripts/run_script | Run Script | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/script-execution.md
POST /public_api/v1/scripts/run_snippet_code_script | Run Snippet Code Script | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/script-execution.md
POST /public_api/v1/system/get_tenant_info | Get Tenant Info | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/system-management.md
POST /public_api/v1/tags/agents/assign | Assign Tags | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/tags/agents/create | Create Tag | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/tags/agents/delete_permanently | Delete Tags Permanently | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/tags/agents/remove | Remove Tags | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/triage_endpoint | Initiate Forensics Triage | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cortex-platform/endpoint-management.md
POST /public_api/v1/widgets/delete | Delete widgets | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/widgets.md
POST /public_api/v1/widgets/get | Get widgets | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/widgets.md
POST /public_api/v1/widgets/insert | Insert or update widgets | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/widgets.md
POST /public_api/v1/xql/add_dataset | Add Dataset | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/dataset-management.md
POST /public_api/v1/xql/get_datasets | Get all datasets | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/dataset-management.md
POST /public_api/v1/xql/get_query_results | Get XQL query results | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/xql-query.md
POST /public_api/v1/xql/get_query_results_stream | Get XQL query results Stream | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/xql-query.md
POST /public_api/v1/xql/get_quota | Get XQL query Quota | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/xql-query.md
POST /public_api/v1/xql/lookups/add_data | Add or update data in a lookup dataset | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/lookup-datasets.md
POST /public_api/v1/xql/lookups/get_data | Get data from a lookup dataset | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/lookup-datasets.md
POST /public_api/v1/xql/lookups/remove_data | Remove data from a lookup dataset | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/lookup-datasets.md
POST /public_api/v1/xql/start_xql_query | Start an XQL query | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/xql-query.md
POST /public_api/v1/yara/delete/ | Delete YARA rules | xsiam-api, xdr-api | docs/xsiam-api/yara-rules-and-scans/yara-rules.md
POST /public_api/v1/yara/get/ | Get YARA rules | xsiam-api, xdr-api | docs/xsiam-api/yara-rules-and-scans/yara-rules.md
POST /public_api/v1/yara/insert/ | Add YARA rules | xsiam-api, xdr-api | docs/xsiam-api/yara-rules-and-scans/yara-rules.md
POST /public_api/v2/cwp/policies | Add CWP Policies (v2) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-workload-protection/policies.md
POST /public_api/v2/xql/delete_dataset | Delete a dataset | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/dataset-management.md
POST /public_api/vulnerability-management/v1/external-scans/assets | Submit assets and vulnerabilities from an external scanner | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/vulnerability-management/bring-your-own-scanner.md
POST /public_api/vulnerability-management/v1/scan | Trigger Scan for an AssetId | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/vulnerability-management/vulnerability-management.md
POST /public_api/xql_library/delete | Delete XQL Queries | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/query-library.md
POST /public_api/xql_library/get | Get XQL Queries | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/query-library.md
POST /public_api/xql_library/insert | Insert or update XQL queries | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/cortex-platform/query-library.md
POST /vulnerability-management/v1/vulnerability-finding/search | List vulnerability findings (paginated) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/vulnerability-management/vulnerability-findings.md
POST /vulnerability-management/v1/vulnerability-finding/snapshot | Bulk export vulnerability findings snapshot | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/vulnerability-management/vulnerability-findings-snapshot.md
POST /vulnerability-management/v1/vulnerability-finding/{platform_id} | Get a single vulnerability finding by platform ID | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/vulnerability-management/vulnerability-findings.md
POST /xsoar/public/v1/settings/credentials | Get all credentials | xsiam-api | docs/xsiam-api/integrations/integrations.md
POST /xsoar/public/v1/settings/credentials/delete | Delete credentials | xsiam-api | docs/xsiam-api/integrations/integrations.md
POST /xsoar/public/v1/settings/integration/fetch-history | Fetch a integration instance's execution history | xsiam-api | docs/xsiam-api/integrations/integrations.md
POST /xsoar/public/v1/settings/integration/reset/{instance_id} | Reset integration instance last run timestamp | xsiam-api | docs/xsiam-api/integrations/integrations.md
POST /xsoar/public/v1/settings/integration/search | Get details on integration instances, engines, and health | xsiam-api | docs/xsiam-api/integrations/integrations.md
PUT /platform/iam/v1/api-key/{api_key_id} | Edit an API key | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/identity-and-access-management-iam/api-keys.md
PUT /platform/iam/v1/scope/{entity_type}/{entity_id} | Edit an existing scope | xsiam-api, cloud-api, xdr-api, agentix-api | docs/xsiam-api/identity-and-access-management-iam/scopes.md
PUT /platform/integration/v1/external-application/{application_id} | Update an existing application (full replacement) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/external-application-management/external-applications.md
PUT /platform/notifications/v1/rule/{rule_uuid} | Edit an existing Alert Notification Rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/alert-notification-rules/alert-notification-rules.md
PUT /public_api/appsec/v1/application/{applicationId} | Update an application | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/applications.md
PUT /public_api/appsec/v1/data_source_instances/{id} | Update an AppSec Data Source | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/data-sources.md
PUT /public_api/appsec/v1/policies/{policyId} | Update an AppSec policy | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/policies.md
PUT /public_api/appsec/v1/repositories/{assetId}/branches | Update an AppSec repository branch | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/repositories.md
PUT /public_api/appsec/v1/repositories/{assetId}/scan-configuration | Update a repository scan configuration | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/aspm-cicd-and-application-security/repositories.md
PUT /public_api/appsec/v1/unified-rules/{ruleId} | Update a unified rule | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/unified-rules/unified-rules.md
PUT /public_api/uvm_public/v1/update_policy/{id} | Update Policy | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/vulnerability-management/vulnerability-management.md
PUT /public_api/v1/cwp/policies/{id} | Update a CWP Policy by ID (v1) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-workload-protection/policies.md
PUT /public_api/v1/cwp/registry_onboarding/instances/{connectorID} | Update a registry connector | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-workload-protection/registry-onboarding.md
PUT /public_api/v2/cwp/policies/{id} | Update a CWP Policy by ID (v2) | xsiam-api, cloud-api, xdr-api | docs/xsiam-api/cloud-workload-protection/policies.md
PUT /xsoar/public/v1/settings/credentials | Create or update credentials | xsiam-api | docs/xsiam-api/integrations/integrations.md
PUT /xsoar/public/v1/settings/integration | Create an instance of an integration | xsiam-api | docs/xsiam-api/integrations/integrations.md
