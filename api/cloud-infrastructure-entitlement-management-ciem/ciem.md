# CIEM
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cloud-infrastructure-entitlement-management-ciem/ciem, xdr-api/cloud-infrastructure-entitlement-management-ciem/ciem, cortex-cloud-api/cloud-infrastructure-entitlement-management-ciem/ciem

APIs for searching and retrieving access information and least privilege access (LPA) recommendations within the Cloud Infrastructure Entitlement Management (CIEM) module.

## Least Privilege Access suggestion for an asset

[only XSIAM]

> Returns least privilege access (LPA) recommendations based on the asset's existing IAM policies or roles. The recommendations preserve all actions performed by the asset during the specified lookback period while minimizing the number of existing policies or roles required. \
> \
> Use this endpoint to apply the returned configuration snippets to remediate over-privileged identities.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM license that has the Cloud Posture Security or Cloud Runtime Security add-on.

[/only]

[only XDR]

> Returns least privilege access (LPA) recommendations based on the asset's existing IAM policies or roles. The recommendations preserve all actions performed by the asset during the specified lookback period while minimizing the number of existing policies or roles required. \
> \
> Use this endpoint to apply the returned configuration snippets to remediate over-privileged identities.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security add-ons.

[/only]

[only CLOUD]

> Returns least privilege access (LPA) recommendations based on the asset's existing IAM policies or roles. The recommendations preserve all actions performed by the asset during the specified lookback period while minimizing the number of existing policies or roles required. \
> \
> Use this endpoint to apply the returned configuration snippets to remediate over-privileged identities.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security.

[/only]

Server: `https://api-yourfqdn`

Tag `CIEM`

**GET** `/public_api/ciem/v1/assets/{assetId}/least-privileged-access` (custom-least-privilege-access-by-uai)
Path parameters: `assetId` (string, required): Unique identifier of the asset.
Query parameters: `output_format` (string, enum: JSON, TERRAFORM, CF, CLI, ALL, required): Format of the remediation configuration snippets returned in `recommendationSnippets`. Supported values depend on the selected `cloud_type`: - `JSON` — Supported for AWS, Azure, and GCP - `TERRAFORM` — Supported for AWS, Azure, and GCP - `CF` — Supported only for AWS (CloudFormation) - `CLI` — Supported only for GCP - `ALL` — Returns all supported formats available for the asset's cloud provider (AWS, Azure, or GCP); `lookback_duration_days` (integer, minimum 1, maximum 365, required): Number of days to look back when evaluating actions performed by the asset. Only actions observed during this lookback period are used to generate the least-privilege configuration.; `cloud_type` (string, enum: AWS, AZURE, GCP, required): Cloud service provider associated with the asset. This value must match the asset's actual cloud provider. The supported `output_format` values depend on the selected cloud provider.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: OK. Indicates that the Least Privilege Access suggestion generated successfully.
  - `CustomLeastPrivilegedAccessResponseDto`
- 400: Bad Request — The request is malformed or contains invalid parameter values.
- 401: Unauthorized — The `Authorization` header is missing or contains an invalid API key.
- 500: Internal Server Error — The server encountered an unexpected error. This may occur if the specified `assetId` does not exist, or if the `output_format` and `cloud_type` combination is not supported for the asset's cloud provider.

Schemas:
- `CustomLeastPrivilegedAccessResponseDto` (object): Response containing the generated Least Privilege Access configuration for the asset.
  - Response containing the generated Least Privilege Access configuration for the asset.
  - `recommendationSnippets` (`RecommendationSnippetsDto`)
  - `recommendedActionType` (string, enum: applySnippets, removeAllPolicies, noActionRequired, manuallyRemoveUnusedActions): The recommended remediation action based on the evaluation of the asset's permissions. - `applySnippets` — The asset has excess permissions. Apply the configuration snippets in `recommendationSnippets` to enforce least-privilege access. - `removeAllPolicies` — No actions were observed during the lookback period. Remove all policies or roles currently assigned to the asset. - `noActionRequired` — The asset's current permissions already satisfy least-privilege requirements. No remediation is needed. - `manuallyRemoveUnusedActions` — The asset has unused permissions that cannot be automatically remediated using configuration snippets. Review and remove the unused permissions manually.
  - `verdicts` (array of `LeastPrivilegedPermissionVerdict`): List of permission verdicts for each action associated with the asset. Each verdict indicates whether the action should be kept or removed based on usage during the lookback period.
- `LeastPrivilegedPermissionVerdict` (object): List of permission verdicts for actions associated with the asset. Each verdict indicates whether an action should be retained or removed based on its usage during the specified lookback period.
  - List of permission verdicts for actions associated with the asset. Each verdict indicates whether an action should be retained or removed based on its usage during the specified lookback period.
  - `actionName` (string): The cloud permission action that was evaluated. The format varies by cloud provider (for example, `s3:PutObject` for AWS, `Microsoft.Compute/disks/write` for Azure, or `compute.instances.get` for GCP).
  - `policyName` (string): Name of the policy or role that grants the evaluated action.
  - `recommendation` (string, enum: Keep, Remove): Recommended action for the evaluated permission. - `Keep` — The action was used during the lookback period and should be retained. - `Remove` — The action was not used during the lookback period and should be removed to enforce least privilege.
  - `source` (string, enum: CIEM_LAST_ACCESS, ACCESS_ADVISOR): Source of the access data used to determine the recommendation. - `CIEM_LAST_ACCESS` — Based on last-access activity collected by CIEM. - `ACCESS_ADVISOR` — Based on access advisor data provided by the cloud provider (for example, AWS IAM Access Advisor), which reports the last time a service was accessed.
- `RecommendationSnippetsDto` (object): Remediation configuration snippets for applying the recommended least-privilege permissions. Depending on the requested `output_format`, one or more fields are populated.
  - Remediation configuration snippets for applying the recommended least-privilege permissions. Depending on the requested `output_format`, one or more fields are populated.
  - `cli` (array of string): Remediation snippets as Google Cloud CLI (gcloud) commands. Returned when `output_format=CLI` or `output_format=ALL`. Supported for GCP only.
  - `cloudFormation` (array of string): Remediation snippets in AWS CloudFormation format. Returned when `output_format=CF` or `output_format=ALL`. Supported for AWS only. Items: An AWS CloudFormation template fragment string defining the least-privilege IAM policy or role.
  - `json` (array of string): Remediation snippets in JSON format. Returned when `output_format=JSON` or `output_format=ALL`. Supported for AWS, Azure, and GCP. Items: A serialized JSON string representing a single cloud API call. Parse this string as JSON to access the `url` and `body` fields.
  - `terraform` (array of string): Remediation snippets in Terraform format. Returned when `output_format=TERRAFORM` or `output_format=ALL`. Supported for AWS, Azure, and GCP. Items: A Terraform HCL resource block string defining the least-privilege role or policy.

## Retrieve the resources a source identity can access

[only XSIAM]

> Retrieves access data for a specific source identity or cloud resource, identified by its Unique Asset Identifier (UAI). Returns all access entries where this asset is the source of permissions, mapping out every resource it can reach.\
> \
> Use this endpoint to answer "what can this identity access?". Typical source assets are human identities and non-human identities such as compute instances (for example, \`AWS::EC2::Instance\`), service accounts, and serverless functions.\
> \
> Supports optional filtering, sorting, and pagination via an optional request body and query parameter.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM license that has the Cloud Posture Security or Cloud Runtime Security add-on.

[/only]

[only XDR]

> Retrieves access data for a specific source identity or cloud resource, identified by its Unique Asset Identifier (UAI). Returns all access entries where this asset is the source of permissions, mapping out every resource it can reach.\
> \
> Use this endpoint to answer "what can this identity access?". Typical source assets are human identities and non-human identities such as compute instances (for example, \`AWS::EC2::Instance\`), service accounts, and serverless functions.\
> \
> Supports optional filtering, sorting, and pagination via an optional request body and query parameter.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security add-ons.

[/only]

[only CLOUD]

> Retrieves access data for a specific source identity or cloud resource, identified by its Unique Asset Identifier (UAI). Returns all access entries where this asset is the source of permissions, mapping out every resource it can reach.\
> \
> Use this endpoint to answer "what can this identity access?". Typical source assets are human identities and non-human identities such as compute instances (for example, \`AWS::EC2::Instance\`), service accounts, and serverless functions.\
> \
> Supports optional filtering, sorting, and pagination via an optional request body and query parameter.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security.

[/only]

Server: `https://api-yourfqdn`

Tag `CIEM`

**GET** `/public_api/ciem/v1/access/source/{source_uai}` (ciemAccessGetBySource)
Path parameters: `source_uai` (string, required): The Unique Asset Identifier (UAI) of the source identity or cloud resource whose outbound access you want to retrieve.
Query parameters: `next_page_token` (string): Base64-encoded pagination token from a previous response to fetch the next page of results.
Headers: `x-xdr-auth-id` (string, required): {api_key_id}; `Authorization` (string, required): {api_key}; `Content-Type` (string, enum: application/json, required): Specifies the request body format.
Request body (application/json): Optional request body for filtering and sorting results.:
- `CiemAccessGetRequest`
Responses:
- 200: Successful response with access details for the specified source.
  - `CiemAccessGetResponse`
- 400: Bad Request. Invalid parameters or pagination token.
  - `ErrorResponse`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `ErrorResponse`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `ErrorResponse`
- 404: Not Found. The specified source UAI does not exist.
  - `ErrorResponse`
- 429: Too Many Requests. The request rate limit has been exceeded.
  - `ErrorResponse`
- 500: Internal server error. A unified status for API communication type errors.
  - `ErrorResponse`
- 502: Bad Gateway. The server received an invalid response from an upstream server.
  - `ErrorResponse`
- 503: Service Unavailable. The service is temporarily unavailable.
  - `ErrorResponse`

Schemas:
- `CiemAccessGetRequest` (object): Optional request body for CIEM access GET endpoints, supporting filtering and sorting.
  - Optional request body for CIEM access GET endpoints, supporting filtering and sorting.
  - `filter` (object): Optional filters to apply to the results.
    - `AND` (array of `GetFilterObject`): A list of filter conditions combined with AND logic.
  - `sort` (array of `SortObject`, minItems 1, maxItems 1): Optional sorting criteria for the results. The sort array is passed through as-is to the underlying Cortex Platform data endpoint.
- `CiemAccessGetResponse` (object): Response object for CIEM access GET endpoints.
  - Response object for CIEM access GET endpoints.
  - `DATA` (array of `CiemAccessGetEntry`): An array of access entries matching the specified UAI.
  - `FILTER_COUNT` (integer int32): The number of results matching the applied filters.
  - `TOTAL_COUNT` (integer int32): The total number of available access records.
  - `metadata` (object): Pagination metadata. The `next_page_token` field is present only when additional pages are available.
    - `next_page_token` (string): A base64-encoded token to retrieve the next page of results. Absent on the last page.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (object)
      - `err_msg` (string)
    - `err_msg` (string)
- `CiemAccessGetEntry` (object): Represents a single access entry returned by the CIEM access GET endpoints.
  - Represents a single access entry returned by the CIEM access GET endpoints.
  - `access_levels` (array of string): Access levels granted
  - `account_access_transformed` (string): Transformed account access details
  - `actions` (object): Map of access levels to their permitted actions. Each key is an access level name, and the value is an array of action strings within that access level.
    - (any key: array of string)
  - `actions_count` (integer): Total number of actions
  - `destCategory` (string, enum: Human, Non-human, Cloud Service Account, IAM Group, IAM Policy): Category of the destination entity. Valid values include: - `Human`: All cloud, identity provider (IdP), and platform users. - `Non-human`: Machine identities that can assume permissions and perform cloud Identity and Access Management (IAM) actions such as VMs and functions. - `Cloud Service Account`: A category unifying AWS roles, Microsoft Azure service accounts and managed identities, and GCP service accounts. - `IAM Group`: IAM group, which is a collection of IAM users. - `IAM Policy`: Permission documents, such as AWS policies, Azure roles, and GCP roles.
  - `dest_cloud_account_id` (string): Destination cloud account ID
  - `dest_cloud_account_name` (string): Name of the destination cloud account
  - `dest_cloud_region` (string): Destination cloud region
  - `dest_cloud_resource_id` (string): Destination cloud resource ID
  - `dest_cloud_resource_name` (string): Name of the destination cloud resource
  - `dest_cloud_resource_type` (string): Type of the destination cloud resource
  - `dest_cloud_resource_uai` (string): Destination cloud resource UAI
  - `dest_cloud_service_name` (string): Name of the destination cloud service
  - `dest_grouping_value` (string): Grouping value for the destination entity. For internal use; not intended for external consumption.
  - `destination_access_labels` (array of string): Labels describing access to data
  - `excessive_policies_count` (integer): Number of excessive policies
  - `grantedby_cloud_entity_id` (string): Granted by cloud entity ID
  - `grantedby_cloud_entity_name` (string): Name of the cloud entity that granted access
  - `grantedby_cloud_entity_type` (string): Type of the cloud entity that granted access
  - `grantedby_cloud_entity_uai` (string): Granted by cloud entity UAI
  - `granterCategory` (string, enum: Human, Non-human, Cloud Service Account, IAM Group, IAM Policy): Category of the granter entity. Valid values include: - `Human`: All cloud, identity provider (IdP), and platform users. - `Non-human`: Machine identities that can assume permissions and perform cloud Identity and Access Management (IAM) actions such as VMs and functions. - `Cloud Service Account`: A category unifying AWS roles, Microsoft Azure service accounts and managed identities, and GCP service accounts. - `IAM Group`: IAM group, which is a collection of IAM users. - `IAM Policy`: Permission documents, such as AWS policies, Azure roles, and GCP roles.
  - `granter_grouping_value` (string): Grouping value for the granter entity. For internal use; not intended for external consumption.
  - `is_last_access_supported` (boolean): Indicates if last access tracking is supported
  - `last_used` (string date-time): Timestamp of when access was last used
  - `permission_scope` (string): Scope of the permission
  - `sourceCategory` (string, enum: Human, Non-human, Cloud Service Account, IAM Group, IAM Policy): Category of the source entity. Valid values include: - `Human`: All cloud, identity provider (IdP), and platform users. - `Non-human`: Machine identities that can assume permissions and perform cloud Identity and Access Management (IAM) actions such as VMs and functions. - `Cloud Service Account`: A category unifying AWS roles, Microsoft Azure service accounts and managed identities, and GCP service accounts. - `IAM Group`: IAM group, which is a collection of IAM users. - `IAM Policy`: Permission documents, such as AWS policies, Azure roles, and GCP roles.
  - `sourceVendorName` (string): Name of the source vendor
  - `source_cloud_account_id` (string): Source cloud account ID
  - `source_cloud_account_is_vendor` (boolean): Indicates if the source account is a known vendor
  - `source_cloud_account_name` (string): Name of the source cloud account
  - `source_cloud_region` (string): Source cloud region
  - `source_cloud_resource_id` (string): Source cloud resource ID
  - `source_cloud_resource_name` (string): Name of the source cloud resource
  - `source_cloud_resource_type` (string): Type of the source cloud resource
  - `source_cloud_resource_uai` (string): Source cloud resource UAI
  - `source_cloud_service_name` (string): Name of the source cloud service
  - `source_grouping_value` (string): Grouping value for the source entity. For internal use; not intended for external consumption.
  - `unused_actions_count` (integer): Number of unused actions
- `GetFilterObject` (object): Filter object for the CIEM access GET endpoints.
  - Filter object for the CIEM access GET endpoints.
  - `SEARCH_FIELD` (string, required, enum: access_levels, account_access_transformed, dest_cloud_account_id, dest_cloud_account_name, dest_cloud_region, dest_cloud_resource_id, dest_cloud_resource_name, dest_cloud_resource_type, dest_cloud_resource_uai, dest_cloud_service_name, destCategory, destination_access_labels, excessive_policies_count, grantedby_cloud_entity_id, grantedby_cloud_entity_name, grantedby_cloud_entity_type, grantedby_cloud_entity_uai, granterCategory, last_used, permission_scope, source_cloud_account_id, source_cloud_account_is_vendor, source_cloud_account_name, source_cloud_region, source_cloud_resource_id, source_cloud_resource_name, source_cloud_resource_type, source_cloud_resource_uai, source_cloud_service_name, sourceCategory, sourceVendorName, unused_actions_count): Identifies the field to filter.
  - `SEARCH_TYPE` (string, required, enum: EQ): Identifies the comparison operator you want to use for this filter. Valid values are: - `EQ`
  - `SEARCH_VALUE` (string, required): Value that this filter must match.
- `SortObject` (object)
  - `field` (string, required, enum: account_access_transformed, dest_cloud_account_id, dest_cloud_account_name, dest_cloud_resource_id, dest_cloud_resource_name, dest_cloud_resource_type, dest_cloud_resource_uai, dest_cloud_service_name, excessive_policies_count, grantedby_cloud_entity_id, grantedby_cloud_entity_name, grantedby_cloud_entity_type, grantedby_cloud_entity_uai, is_last_access_supported, last_used, permission_scope, source_cloud_account_id, source_cloud_account_is_vendor, source_cloud_account_name, source_cloud_resource_id, source_cloud_resource_name, source_cloud_resource_type, source_cloud_resource_uai, source_cloud_service_name, unused_actions_count): The field to sort by.
  - `order` (string, required, enum: ASC, DESC): The sort order.

## Retrieve the access conferred by a permission-granting entity

[only XSIAM]

> Retrieves access data for a specific granter entity, identified by its Unique Asset Identifier (UAI). A granter is the entity that confers permissions rather than the identity using them or the resource being reached. Returns all access entries mediated by this entity.\
> \
> Use this endpoint to answer "what access does this permission grant confer, and to whom?". Typical granter entities are permission constructs such as IAM roles, IAM groups, and IAM policies.\
> \
> Supports optional filtering, sorting, and pagination via an optional request body and query parameter.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM license that has the Cloud Posture Security or Cloud Runtime Security add-on.

[/only]

[only XDR]

> Retrieves access data for a specific granter entity, identified by its Unique Asset Identifier (UAI). A granter is the entity that confers permissions rather than the identity using them or the resource being reached. Returns all access entries mediated by this entity.\
> \
> Use this endpoint to answer "what access does this permission grant confer, and to whom?". Typical granter entities are permission constructs such as IAM roles, IAM groups, and IAM policies.\
> \
> Supports optional filtering, sorting, and pagination via an optional request body and query parameter.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security add-ons.

[/only]

[only CLOUD]

> Retrieves access data for a specific granter entity, identified by its Unique Asset Identifier (UAI). A granter is the entity that confers permissions rather than the identity using them or the resource being reached. Returns all access entries mediated by this entity.\
> \
> Use this endpoint to answer "what access does this permission grant confer, and to whom?". Typical granter entities are permission constructs such as IAM roles, IAM groups, and IAM policies.\
> \
> Supports optional filtering, sorting, and pagination via an optional request body and query parameter.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security.

[/only]

Server: `https://api-yourfqdn`

Tag `CIEM`

**GET** `/public_api/ciem/v1/access/granter/{granter_uai}` (ciemAccessGetByGranter)
Path parameters: `granter_uai` (string, required): The Unique Asset Identifier (UAI) of the granter entity whose conferred access you want to retrieve.
Query parameters: `next_page_token` (string): Base64-encoded pagination token from a previous response to fetch the next page of results.
Headers: `x-xdr-auth-id` (string, required): {api_key_id}; `Authorization` (string, required): {api_key}; `Content-Type` (string, enum: application/json, required): Specifies the request body format.
Request body (application/json): Optional request body for filtering and sorting results.:
- `CiemAccessGetRequest`
Responses:
- 200: Successful response with access details for the specified granter.
  - `CiemAccessGetResponse`
- 400: Bad Request. Invalid parameters or pagination token.
  - `ErrorResponse`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `ErrorResponse`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `ErrorResponse`
- 404: Not Found. The specified granter UAI does not exist.
  - `ErrorResponse`
- 429: Too Many Requests. The request rate limit has been exceeded.
  - `ErrorResponse`
- 500: Internal server error. A unified status for API communication type errors.
  - `ErrorResponse`
- 502: Bad Gateway. The server received an invalid response from an upstream server.
  - `ErrorResponse`
- 503: Service Unavailable. The service is temporarily unavailable.
  - `ErrorResponse`

Schemas:
- `CiemAccessGetRequest` (object): Optional request body for CIEM access GET endpoints, supporting filtering and sorting.
  - Optional request body for CIEM access GET endpoints, supporting filtering and sorting.
  - `filter` (object): Optional filters to apply to the results.
    - `AND` (array of `GetFilterObject`): A list of filter conditions combined with AND logic.
  - `sort` (array of `SortObject`, minItems 1, maxItems 1): Optional sorting criteria for the results. The sort array is passed through as-is to the underlying Cortex Platform data endpoint.
- `CiemAccessGetResponse` (object): Response object for CIEM access GET endpoints.
  - Response object for CIEM access GET endpoints.
  - `DATA` (array of `CiemAccessGetEntry`): An array of access entries matching the specified UAI.
  - `FILTER_COUNT` (integer int32): The number of results matching the applied filters.
  - `TOTAL_COUNT` (integer int32): The total number of available access records.
  - `metadata` (object): Pagination metadata. The `next_page_token` field is present only when additional pages are available.
    - `next_page_token` (string): A base64-encoded token to retrieve the next page of results. Absent on the last page.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (object)
      - `err_msg` (string)
    - `err_msg` (string)
- `CiemAccessGetEntry` (object): Represents a single access entry returned by the CIEM access GET endpoints.
  - Represents a single access entry returned by the CIEM access GET endpoints.
  - `access_levels` (array of string): Access levels granted
  - `account_access_transformed` (string): Transformed account access details
  - `actions` (object): Map of access levels to their permitted actions. Each key is an access level name, and the value is an array of action strings within that access level.
    - (any key: array of string)
  - `actions_count` (integer): Total number of actions
  - `destCategory` (string, enum: Human, Non-human, Cloud Service Account, IAM Group, IAM Policy): Category of the destination entity. Valid values include: - `Human`: All cloud, identity provider (IdP), and platform users. - `Non-human`: Machine identities that can assume permissions and perform cloud Identity and Access Management (IAM) actions such as VMs and functions. - `Cloud Service Account`: A category unifying AWS roles, Microsoft Azure service accounts and managed identities, and GCP service accounts. - `IAM Group`: IAM group, which is a collection of IAM users. - `IAM Policy`: Permission documents, such as AWS policies, Azure roles, and GCP roles.
  - `dest_cloud_account_id` (string): Destination cloud account ID
  - `dest_cloud_account_name` (string): Name of the destination cloud account
  - `dest_cloud_region` (string): Destination cloud region
  - `dest_cloud_resource_id` (string): Destination cloud resource ID
  - `dest_cloud_resource_name` (string): Name of the destination cloud resource
  - `dest_cloud_resource_type` (string): Type of the destination cloud resource
  - `dest_cloud_resource_uai` (string): Destination cloud resource UAI
  - `dest_cloud_service_name` (string): Name of the destination cloud service
  - `dest_grouping_value` (string): Grouping value for the destination entity. For internal use; not intended for external consumption.
  - `destination_access_labels` (array of string): Labels describing access to data
  - `excessive_policies_count` (integer): Number of excessive policies
  - `grantedby_cloud_entity_id` (string): Granted by cloud entity ID
  - `grantedby_cloud_entity_name` (string): Name of the cloud entity that granted access
  - `grantedby_cloud_entity_type` (string): Type of the cloud entity that granted access
  - `grantedby_cloud_entity_uai` (string): Granted by cloud entity UAI
  - `granterCategory` (string, enum: Human, Non-human, Cloud Service Account, IAM Group, IAM Policy): Category of the granter entity. Valid values include: - `Human`: All cloud, identity provider (IdP), and platform users. - `Non-human`: Machine identities that can assume permissions and perform cloud Identity and Access Management (IAM) actions such as VMs and functions. - `Cloud Service Account`: A category unifying AWS roles, Microsoft Azure service accounts and managed identities, and GCP service accounts. - `IAM Group`: IAM group, which is a collection of IAM users. - `IAM Policy`: Permission documents, such as AWS policies, Azure roles, and GCP roles.
  - `granter_grouping_value` (string): Grouping value for the granter entity. For internal use; not intended for external consumption.
  - `is_last_access_supported` (boolean): Indicates if last access tracking is supported
  - `last_used` (string date-time): Timestamp of when access was last used
  - `permission_scope` (string): Scope of the permission
  - `sourceCategory` (string, enum: Human, Non-human, Cloud Service Account, IAM Group, IAM Policy): Category of the source entity. Valid values include: - `Human`: All cloud, identity provider (IdP), and platform users. - `Non-human`: Machine identities that can assume permissions and perform cloud Identity and Access Management (IAM) actions such as VMs and functions. - `Cloud Service Account`: A category unifying AWS roles, Microsoft Azure service accounts and managed identities, and GCP service accounts. - `IAM Group`: IAM group, which is a collection of IAM users. - `IAM Policy`: Permission documents, such as AWS policies, Azure roles, and GCP roles.
  - `sourceVendorName` (string): Name of the source vendor
  - `source_cloud_account_id` (string): Source cloud account ID
  - `source_cloud_account_is_vendor` (boolean): Indicates if the source account is a known vendor
  - `source_cloud_account_name` (string): Name of the source cloud account
  - `source_cloud_region` (string): Source cloud region
  - `source_cloud_resource_id` (string): Source cloud resource ID
  - `source_cloud_resource_name` (string): Name of the source cloud resource
  - `source_cloud_resource_type` (string): Type of the source cloud resource
  - `source_cloud_resource_uai` (string): Source cloud resource UAI
  - `source_cloud_service_name` (string): Name of the source cloud service
  - `source_grouping_value` (string): Grouping value for the source entity. For internal use; not intended for external consumption.
  - `unused_actions_count` (integer): Number of unused actions
- `GetFilterObject` (object): Filter object for the CIEM access GET endpoints.
  - Filter object for the CIEM access GET endpoints.
  - `SEARCH_FIELD` (string, required, enum: access_levels, account_access_transformed, dest_cloud_account_id, dest_cloud_account_name, dest_cloud_region, dest_cloud_resource_id, dest_cloud_resource_name, dest_cloud_resource_type, dest_cloud_resource_uai, dest_cloud_service_name, destCategory, destination_access_labels, excessive_policies_count, grantedby_cloud_entity_id, grantedby_cloud_entity_name, grantedby_cloud_entity_type, grantedby_cloud_entity_uai, granterCategory, last_used, permission_scope, source_cloud_account_id, source_cloud_account_is_vendor, source_cloud_account_name, source_cloud_region, source_cloud_resource_id, source_cloud_resource_name, source_cloud_resource_type, source_cloud_resource_uai, source_cloud_service_name, sourceCategory, sourceVendorName, unused_actions_count): Identifies the field to filter.
  - `SEARCH_TYPE` (string, required, enum: EQ): Identifies the comparison operator you want to use for this filter. Valid values are: - `EQ`
  - `SEARCH_VALUE` (string, required): Value that this filter must match.
- `SortObject` (object)
  - `field` (string, required, enum: account_access_transformed, dest_cloud_account_id, dest_cloud_account_name, dest_cloud_resource_id, dest_cloud_resource_name, dest_cloud_resource_type, dest_cloud_resource_uai, dest_cloud_service_name, excessive_policies_count, grantedby_cloud_entity_id, grantedby_cloud_entity_name, grantedby_cloud_entity_type, grantedby_cloud_entity_uai, is_last_access_supported, last_used, permission_scope, source_cloud_account_id, source_cloud_account_is_vendor, source_cloud_account_name, source_cloud_resource_id, source_cloud_resource_name, source_cloud_resource_type, source_cloud_resource_uai, source_cloud_service_name, unused_actions_count): The field to sort by.
  - `order` (string, required, enum: ASC, DESC): The sort order.

## Retrieve the identities that can access a destination resource

[only XSIAM]

> Retrieves access data for a specific destination cloud resource, identified by its Unique Asset Identifier (UAI). Returns all access entries where this resource is the target, mapping out every identity that holds access to it.\
> \
> Use this endpoint to answer "who has access to this resource?". Typical destination assets are storage, data, and compute resources (for example, \`AWS::S3::Bucket\`), and the identities returned include both human users and non-human identities such as service accounts.\
> \
> Supports optional filtering, sorting, and pagination via an optional request body and query parameter.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM license that has the Cloud Posture Security or Cloud Runtime Security add-on.

[/only]

[only XDR]

> Retrieves access data for a specific destination cloud resource, identified by its Unique Asset Identifier (UAI). Returns all access entries where this resource is the target, mapping out every identity that holds access to it.\
> \
> Use this endpoint to answer "who has access to this resource?". Typical destination assets are storage, data, and compute resources (for example, \`AWS::S3::Bucket\`), and the identities returned include both human users and non-human identities such as service accounts.\
> \
> Supports optional filtering, sorting, and pagination via an optional request body and query parameter.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security add-ons.

[/only]

[only CLOUD]

> Retrieves access data for a specific destination cloud resource, identified by its Unique Asset Identifier (UAI). Returns all access entries where this resource is the target, mapping out every identity that holds access to it.\
> \
> Use this endpoint to answer "who has access to this resource?". Typical destination assets are storage, data, and compute resources (for example, \`AWS::S3::Bucket\`), and the identities returned include both human users and non-human identities such as service accounts.\
> \
> Supports optional filtering, sorting, and pagination via an optional request body and query parameter.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security.

[/only]

Server: `https://api-yourfqdn`

Tag `CIEM`

**GET** `/public_api/ciem/v1/access/destination/{destination_uai}` (ciemAccessGetByDestination)
Path parameters: `destination_uai` (string, required): The Unique Asset Identifier (UAI) of the destination cloud resource whose inbound access you want to retrieve.
Query parameters: `next_page_token` (string): Base64-encoded pagination token from a previous response to fetch the next page of results.
Headers: `x-xdr-auth-id` (string, required): {api_key_id}; `Authorization` (string, required): {api_key}; `Content-Type` (string, enum: application/json, required): Specifies the request body format.
Request body (application/json): Optional request body for filtering and sorting results.:
- `CiemAccessGetRequest`
Responses:
- 200: Successful response with access details for the specified destination.
  - `CiemAccessGetResponse`
- 400: Bad Request. Invalid parameters or pagination token.
  - `ErrorResponse`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `ErrorResponse`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `ErrorResponse`
- 404: Not Found. The specified destination UAI does not exist.
  - `ErrorResponse`
- 429: Too Many Requests. The request rate limit has been exceeded.
  - `ErrorResponse`
- 500: Internal server error. A unified status for API communication type errors.
  - `ErrorResponse`
- 502: Bad Gateway. The server received an invalid response from an upstream server.
  - `ErrorResponse`
- 503: Service Unavailable. The service is temporarily unavailable.
  - `ErrorResponse`

Schemas:
- `CiemAccessGetRequest` (object): Optional request body for CIEM access GET endpoints, supporting filtering and sorting.
  - Optional request body for CIEM access GET endpoints, supporting filtering and sorting.
  - `filter` (object): Optional filters to apply to the results.
    - `AND` (array of `GetFilterObject`): A list of filter conditions combined with AND logic.
  - `sort` (array of `SortObject`, minItems 1, maxItems 1): Optional sorting criteria for the results. The sort array is passed through as-is to the underlying Cortex Platform data endpoint.
- `CiemAccessGetResponse` (object): Response object for CIEM access GET endpoints.
  - Response object for CIEM access GET endpoints.
  - `DATA` (array of `CiemAccessGetEntry`): An array of access entries matching the specified UAI.
  - `FILTER_COUNT` (integer int32): The number of results matching the applied filters.
  - `TOTAL_COUNT` (integer int32): The total number of available access records.
  - `metadata` (object): Pagination metadata. The `next_page_token` field is present only when additional pages are available.
    - `next_page_token` (string): A base64-encoded token to retrieve the next page of results. Absent on the last page.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (object)
      - `err_msg` (string)
    - `err_msg` (string)
- `CiemAccessGetEntry` (object): Represents a single access entry returned by the CIEM access GET endpoints.
  - Represents a single access entry returned by the CIEM access GET endpoints.
  - `access_levels` (array of string): Access levels granted
  - `account_access_transformed` (string): Transformed account access details
  - `actions` (object): Map of access levels to their permitted actions. Each key is an access level name, and the value is an array of action strings within that access level.
    - (any key: array of string)
  - `actions_count` (integer): Total number of actions
  - `destCategory` (string, enum: Human, Non-human, Cloud Service Account, IAM Group, IAM Policy): Category of the destination entity. Valid values include: - `Human`: All cloud, identity provider (IdP), and platform users. - `Non-human`: Machine identities that can assume permissions and perform cloud Identity and Access Management (IAM) actions such as VMs and functions. - `Cloud Service Account`: A category unifying AWS roles, Microsoft Azure service accounts and managed identities, and GCP service accounts. - `IAM Group`: IAM group, which is a collection of IAM users. - `IAM Policy`: Permission documents, such as AWS policies, Azure roles, and GCP roles.
  - `dest_cloud_account_id` (string): Destination cloud account ID
  - `dest_cloud_account_name` (string): Name of the destination cloud account
  - `dest_cloud_region` (string): Destination cloud region
  - `dest_cloud_resource_id` (string): Destination cloud resource ID
  - `dest_cloud_resource_name` (string): Name of the destination cloud resource
  - `dest_cloud_resource_type` (string): Type of the destination cloud resource
  - `dest_cloud_resource_uai` (string): Destination cloud resource UAI
  - `dest_cloud_service_name` (string): Name of the destination cloud service
  - `dest_grouping_value` (string): Grouping value for the destination entity. For internal use; not intended for external consumption.
  - `destination_access_labels` (array of string): Labels describing access to data
  - `excessive_policies_count` (integer): Number of excessive policies
  - `grantedby_cloud_entity_id` (string): Granted by cloud entity ID
  - `grantedby_cloud_entity_name` (string): Name of the cloud entity that granted access
  - `grantedby_cloud_entity_type` (string): Type of the cloud entity that granted access
  - `grantedby_cloud_entity_uai` (string): Granted by cloud entity UAI
  - `granterCategory` (string, enum: Human, Non-human, Cloud Service Account, IAM Group, IAM Policy): Category of the granter entity. Valid values include: - `Human`: All cloud, identity provider (IdP), and platform users. - `Non-human`: Machine identities that can assume permissions and perform cloud Identity and Access Management (IAM) actions such as VMs and functions. - `Cloud Service Account`: A category unifying AWS roles, Microsoft Azure service accounts and managed identities, and GCP service accounts. - `IAM Group`: IAM group, which is a collection of IAM users. - `IAM Policy`: Permission documents, such as AWS policies, Azure roles, and GCP roles.
  - `granter_grouping_value` (string): Grouping value for the granter entity. For internal use; not intended for external consumption.
  - `is_last_access_supported` (boolean): Indicates if last access tracking is supported
  - `last_used` (string date-time): Timestamp of when access was last used
  - `permission_scope` (string): Scope of the permission
  - `sourceCategory` (string, enum: Human, Non-human, Cloud Service Account, IAM Group, IAM Policy): Category of the source entity. Valid values include: - `Human`: All cloud, identity provider (IdP), and platform users. - `Non-human`: Machine identities that can assume permissions and perform cloud Identity and Access Management (IAM) actions such as VMs and functions. - `Cloud Service Account`: A category unifying AWS roles, Microsoft Azure service accounts and managed identities, and GCP service accounts. - `IAM Group`: IAM group, which is a collection of IAM users. - `IAM Policy`: Permission documents, such as AWS policies, Azure roles, and GCP roles.
  - `sourceVendorName` (string): Name of the source vendor
  - `source_cloud_account_id` (string): Source cloud account ID
  - `source_cloud_account_is_vendor` (boolean): Indicates if the source account is a known vendor
  - `source_cloud_account_name` (string): Name of the source cloud account
  - `source_cloud_region` (string): Source cloud region
  - `source_cloud_resource_id` (string): Source cloud resource ID
  - `source_cloud_resource_name` (string): Name of the source cloud resource
  - `source_cloud_resource_type` (string): Type of the source cloud resource
  - `source_cloud_resource_uai` (string): Source cloud resource UAI
  - `source_cloud_service_name` (string): Name of the source cloud service
  - `source_grouping_value` (string): Grouping value for the source entity. For internal use; not intended for external consumption.
  - `unused_actions_count` (integer): Number of unused actions
- `GetFilterObject` (object): Filter object for the CIEM access GET endpoints.
  - Filter object for the CIEM access GET endpoints.
  - `SEARCH_FIELD` (string, required, enum: access_levels, account_access_transformed, dest_cloud_account_id, dest_cloud_account_name, dest_cloud_region, dest_cloud_resource_id, dest_cloud_resource_name, dest_cloud_resource_type, dest_cloud_resource_uai, dest_cloud_service_name, destCategory, destination_access_labels, excessive_policies_count, grantedby_cloud_entity_id, grantedby_cloud_entity_name, grantedby_cloud_entity_type, grantedby_cloud_entity_uai, granterCategory, last_used, permission_scope, source_cloud_account_id, source_cloud_account_is_vendor, source_cloud_account_name, source_cloud_region, source_cloud_resource_id, source_cloud_resource_name, source_cloud_resource_type, source_cloud_resource_uai, source_cloud_service_name, sourceCategory, sourceVendorName, unused_actions_count): Identifies the field to filter.
  - `SEARCH_TYPE` (string, required, enum: EQ): Identifies the comparison operator you want to use for this filter. Valid values are: - `EQ`
  - `SEARCH_VALUE` (string, required): Value that this filter must match.
- `SortObject` (object)
  - `field` (string, required, enum: account_access_transformed, dest_cloud_account_id, dest_cloud_account_name, dest_cloud_resource_id, dest_cloud_resource_name, dest_cloud_resource_type, dest_cloud_resource_uai, dest_cloud_service_name, excessive_policies_count, grantedby_cloud_entity_id, grantedby_cloud_entity_name, grantedby_cloud_entity_type, grantedby_cloud_entity_uai, is_last_access_supported, last_used, permission_scope, source_cloud_account_id, source_cloud_account_is_vendor, source_cloud_account_name, source_cloud_resource_id, source_cloud_resource_name, source_cloud_resource_type, source_cloud_resource_uai, source_cloud_service_name, unused_actions_count): The field to sort by.
  - `order` (string, required, enum: ASC, DESC): The sort order.
