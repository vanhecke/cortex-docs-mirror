# Policies
Applies to: XSIAM XDR CLOUD
Other versions: XSIAM XDR CLOUD `../aspm-cicd-and-application-security/policies.md`
src: xsiam-api/cloud-workload-protection/policies, xdr-api/cloud-workload-protection/policies, cortex-cloud-api/cloud-workload-protection/policies

APIs for managing Cloud Workload Policies

## Get CWP Policies (v2)

[only XSIAM]

> Fetches a list of all CWP policy instances. You can filter the results by policy type (e.g., COMPLIANCE, MALWARE, SECRET, TRUSTED\_IMAGES). By default, all policy types are returned. Use the disableVerbose flag to optimize performance by skipping asset group data updates.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Fetches a list of all CWP policy instances. You can filter the results by policy type (e.g., COMPLIANCE, MALWARE, SECRET, TRUSTED\_IMAGES). By default, all policy types are returned. Use the disableVerbose flag to optimize performance by skipping asset group data updates.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on or the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Fetches a list of all CWP policy instances. You can filter the results by policy type (e.g., COMPLIANCE, MALWARE, SECRET, TRUSTED\_IMAGES). By default, all policy types are returned. Use the disableVerbose flag to optimize performance by skipping asset group data updates.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Policies`

**GET** `/public_api/v2/cwp/policies` (getv2CwpPolicies)
Query parameters: `types` (array of `PolicyType`): The policies type; `disableVerbose` (boolean, default `false`): Flag to bypass calling platform for asset groups data when fetching policies. Note that this means asset groups will not be updated upon fetching policies.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Success
  - `GetPoliciesResponseV2`
- 400: Client error
  - `PublicAPIErrorResponse`
- 500: Service had unexpected internal error
  - `PublicAPIErrorResponse`

Schemas:
- `PolicyType` (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
  - (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
- `GetPoliciesResponseV2` (array of `PolicyGetResponseDataV2`): The response you get when calling the `get policies V2` path
  - (array of `PolicyGetResponseDataV2`): The response you get when calling the `get policies V2` path
- `PublicAPIErrorResponse` (object)
  - `err_msg` (string, required): The error message
  - `metadata` (`PublicAPIErrorMetadata`, required)
- `Code` (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
  - (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
- `EvaluationMode` (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
  - (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
- `EvaluationStage` (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
  - (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
- `PolicyGetResponseDataV2` (object): The schema of a returned policy
  - The schema of a returned policy
  - `action` (`PolicyAction`, required)
  - `assetGroups` (array of string, required)
  - `assetGroupsIDs` (array of integer, required)
  - `assetScope` (string byte, required)
  - `condition` (string byte, required)
  - `createdAt` (string date-time, required)
  - `createdBy` (string, required)
  - `description` (string, required)
  - `disabled` (boolean, required)
  - `evaluationModes` (array of `EvaluationMode`, required)
  - `evaluationStage` (`EvaluationStage`, required)
  - `exception` (string byte, required)
  - `gracePeriod` (string, required): Grace period duration string in days
  - `id` (string, required)
  - `missingInformationAction` (`PolicyAction`)
  - `modifiedAt` (string date-time, required)
  - `name` (string, required)
  - `policyRules` (array of `PolicyRuleGetResponseData`, required): Array of policy_rule objects related to the policy
  - `remediationGuidance` (string, required)
  - `revision` (integer, required)
  - `severity` (`PolicySeverity`, required)
  - `type` (`PolicyType`, required)
  - `unifiedPolicyId` (string)
  - `usingSystemAssetGroups` (boolean, required)
- `PolicyRuleGetResponseData` (object): The schema of policy_rule object
  - The schema of policy_rule object
  - `action` (`PolicyAction`, required)
  - `id` (string, required)
  - `policy_id` (string, required)
  - `policy_revision` (integer, required)
  - `remediation_guidance` (string, required)
  - `rule_id` (string, required)
  - `rule_name` (string, required)
  - `severity` (`PolicySeverity`, required)
  - `user_remediation_guidance` (string, required): Additional remediation guidance that can be added to the rule’s predefined guidance.
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
- `PublicAPIErrorMetadata` (object): Details for the PublicAPIError
  - Details for the PublicAPIError
  - `code` (`Code`, required)

## Add CWP Policies (v2)

[only XSIAM]

> Creates new CWP policy. This version supports advanced configuration including policyRules, gracePeriod, and usingSystemAssetGroups.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Creates new CWP policy. This version supports advanced configuration including policyRules, gracePeriod, and usingSystemAssetGroups.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on or the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Creates new CWP policy. This version supports advanced configuration including policyRules, gracePeriod, and usingSystemAssetGroups.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Policies`

**POST** `/public_api/v2/cwp/policies` (addv2CwpPolicies)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json; charset=UTF-8, required): Policy to add.:
- `PolicyPostRequestDataV2`
Responses:
- 201: Success
  - `id` (string)
- 400: Client error
  - `PublicAPIErrorResponse`
- 403: Forbidden error
  - `PublicAPIErrorResponse`
- 500: Service had unexpected internal error
  - `PublicAPIErrorResponse`

Schemas:
- `PolicyPostRequestDataV2` (object): The schema of a created policy
  - The schema of a created policy
  - `action` (`PolicyAction`, required)
  - `assetGroups` (array of string, required)
  - `assetGroupsIDs` (array of integer, required)
  - `assetScope` (string byte, required)
  - `condition` (string byte, required)
  - `createdBy` (string, required)
  - `description` (string, required)
  - `disabled` (boolean, required)
  - `evaluationModes` (array of `EvaluationMode`, required)
  - `evaluationStage` (`EvaluationStage`, required)
  - `exception` (string byte, required)
  - `gracePeriod` (string, required): Grace period duration string in days
  - `missingInformationAction` (`PolicyAction`)
  - `name` (string, required)
  - `policyRules` (array of `PolicyRulePostRequestData`, required): Array of policy_rule objects related to the policy
  - `remediationGuidance` (string, required)
  - `severity` (`PolicySeverity`, required)
  - `type` (`PolicyType`, required)
  - `unifiedPolicyId` (string)
  - `usingSystemAssetGroups` (boolean, required)
- `PublicAPIErrorResponse` (object)
  - `err_msg` (string, required): The error message
  - `metadata` (`PublicAPIErrorMetadata`, required)
- `Code` (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
  - (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
- `EvaluationMode` (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
  - (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
- `EvaluationStage` (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
  - (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
- `PolicyRulePostRequestData` (object): The schema of policy_rule object
  - The schema of policy_rule object
  - `action` (`PolicyAction`, required)
  - `rule_id` (string, required)
  - `severity` (`PolicySeverity`, required)
  - `user_remediation_guidance` (string, required)
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
- `PolicyType` (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
  - (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
- `PublicAPIErrorMetadata` (object): Details for the PublicAPIError
  - Details for the PublicAPIError
  - `code` (`Code`, required)

## Get a CWP Policy by ID (v2)

[only XSIAM]

> Fetches the detailed configuration of a single CWP policy identified by its unique ID. This includes associated rules, evaluation stages, and asset scope. Use disableVerbose to exclude platform-specific asset group metadata.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Fetches the detailed configuration of a single CWP policy identified by its unique ID. This includes associated rules, evaluation stages, and asset scope. Use disableVerbose to exclude platform-specific asset group metadata.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on or the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Fetches the detailed configuration of a single CWP policy identified by its unique ID. This includes associated rules, evaluation stages, and asset scope. Use disableVerbose to exclude platform-specific asset group metadata.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Policies`

**GET** `/public_api/v2/cwp/policies/{id}` (getv2CwpPoliciesbyId)
Path parameters: `id` (string, required)
Query parameters: `disableVerbose` (boolean, default `false`): Flag to bypass calling platform for asset groups data when fetching policies. Note that this means asset groups will not be updated upon fetching policies.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Success
  - `PolicyGetResponseDataV2`
- 404: Policy ID not found
  - `PublicAPIErrorResponse`
- 500: Service had unexpected internal error
  - `PublicAPIErrorResponse`

Schemas:
- `PolicyGetResponseDataV2` (object): The schema of a returned policy
  - The schema of a returned policy
  - `action` (`PolicyAction`, required)
  - `assetGroups` (array of string, required)
  - `assetGroupsIDs` (array of integer, required)
  - `assetScope` (string byte, required)
  - `condition` (string byte, required)
  - `createdAt` (string date-time, required)
  - `createdBy` (string, required)
  - `description` (string, required)
  - `disabled` (boolean, required)
  - `evaluationModes` (array of `EvaluationMode`, required)
  - `evaluationStage` (`EvaluationStage`, required)
  - `exception` (string byte, required)
  - `gracePeriod` (string, required): Grace period duration string in days
  - `id` (string, required)
  - `missingInformationAction` (`PolicyAction`)
  - `modifiedAt` (string date-time, required)
  - `name` (string, required)
  - `policyRules` (array of `PolicyRuleGetResponseData`, required): Array of policy_rule objects related to the policy
  - `remediationGuidance` (string, required)
  - `revision` (integer, required)
  - `severity` (`PolicySeverity`, required)
  - `type` (`PolicyType`, required)
  - `unifiedPolicyId` (string)
  - `usingSystemAssetGroups` (boolean, required)
- `PublicAPIErrorResponse` (object)
  - `err_msg` (string, required): The error message
  - `metadata` (`PublicAPIErrorMetadata`, required)
- `Code` (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
  - (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
- `EvaluationMode` (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
  - (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
- `EvaluationStage` (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
  - (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
- `PolicyRuleGetResponseData` (object): The schema of policy_rule object
  - The schema of policy_rule object
  - `action` (`PolicyAction`, required)
  - `id` (string, required)
  - `policy_id` (string, required)
  - `policy_revision` (integer, required)
  - `remediation_guidance` (string, required)
  - `rule_id` (string, required)
  - `rule_name` (string, required)
  - `severity` (`PolicySeverity`, required)
  - `user_remediation_guidance` (string, required): Additional remediation guidance that can be added to the rule’s predefined guidance.
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
- `PolicyType` (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
  - (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
- `PublicAPIErrorMetadata` (object): Details for the PublicAPIError
  - Details for the PublicAPIError
  - `code` (`Code`, required)

## Update a CWP Policy by ID (v2)

[only XSIAM]

> Updates the configuration of an existing CWP policy. The policy ID is mandatory. \
>  Note: The policy revision will be automatically incremented upon a successful update. Fields not provided in the request body will be reset to their default values.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Updates the configuration of an existing CWP policy. The policy ID is mandatory. \
>  Note: The policy revision will be automatically incremented upon a successful update. Fields not provided in the request body will be reset to their default values.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on or the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Updates the configuration of an existing CWP policy. The policy ID is mandatory. \
>  Note: The policy revision will be automatically incremented upon a successful update. Fields not provided in the request body will be reset to their default values.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Policies`

[only XSIAM]

**PUT** `/public_api/v2/cwp/policies/{id}` (updatev2CwpPolicies)
Updates the configuration of an existing CWP policy. The policy ID is mandatory. Note: The policy revision will be automatically incremented upon a successful update. Fields not provided in the request body will be reset to their default values. **Required license:** Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.
Path parameters: `id` (string, required): The policy ID to delete
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json; charset=UTF-8, required): Policy object to update. Policy ID is mandatory. Revision will be auto-incremented. All other data fields in the request will be updated. If a data field is not present, it is considered as filled with the default value and will be updated with the default.:
- `PolicyPutRequestDataV2`
Responses:
- 204: Success
- 400: Client error
  - `PublicAPIErrorResponse`
- 403: Forbidden error
  - `PublicAPIErrorResponse`
- 404: Policy ID not found
  - `PublicAPIErrorResponse`
- 500: Service had unexpected internal error
  - `PublicAPIErrorResponse`

[/only]

[only XDR]

**PUT** `/public_api/v2/cwp/policies/{id}` (updatev2CwpPolicies)
Updates the configuration of an existing CWP policy. The policy ID is mandatory. Note: The policy revision will be automatically incremented upon a successful update. Fields not provided in the request body will be reset to their default values. **Required license:** Requires the Cortex Cloud Runtime Security add-on or the Cortex Cloud Posture Management add-on.
Path parameters: `id` (string, required): The policy ID to delete
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json; charset=UTF-8, required): Policy object to update. Policy ID is mandatory. Revision will be auto-incremented. All other data fields in the request will be updated. If a data field is not present, it is considered as filled with the default value and will be updated with the default.:
- `PolicyPutRequestDataV2`
Responses:
- 204: Success
- 400: Client error
  - `PublicAPIErrorResponse`
- 403: Forbidden error
  - `PublicAPIErrorResponse`
- 404: Policy ID not found
  - `PublicAPIErrorResponse`
- 500: Service had unexpected internal error
  - `PublicAPIErrorResponse`

[/only]

[only CLOUD]

**PUT** `/public_api/v2/cwp/policies/{id}` (updatev2CwpPolicies)
Updates the configuration of an existing CWP policy. The policy ID is mandatory. Note: The policy revision will be automatically incremented upon a successful update. Fields not provided in the request body will be reset to their default values. **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
Path parameters: `id` (string, required): The policy ID to delete
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json; charset=UTF-8, required): Policy object to update. Policy ID is mandatory. Revision will be auto-incremented. All other data fields in the request will be updated. If a data field is not present, it is considered as filled with the default value and will be updated with the default.:
- `PolicyPutRequestDataV2`
Responses:
- 204: Success
- 400: Client error
  - `PublicAPIErrorResponse`
- 403: Forbidden error
  - `PublicAPIErrorResponse`
- 404: Policy ID not found
  - `PublicAPIErrorResponse`
- 500: Service had unexpected internal error
  - `PublicAPIErrorResponse`

[/only]

Schemas:
- `PolicyPutRequestDataV2` (object): The schema of a created policy
  - The schema of a created policy
  - `action` (`PolicyAction`, required)
  - `assetGroups` (array of string, required)
  - `assetGroupsIDs` (array of integer, required)
  - `assetScope` (string byte, required)
  - `condition` (string byte, required)
  - `createdBy` (string)
  - `description` (string, required)
  - `disabled` (boolean, required)
  - `evaluationModes` (array of `EvaluationMode`, required)
  - `evaluationStage` (`EvaluationStage`, required)
  - `exception` (string byte, required)
  - `gracePeriod` (string, required): Grace period duration string in days
  - `id` (string, required)
  - `missingInformationAction` (`PolicyAction`)
  - `name` (string, required)
  - `policyRules` (array of `PolicyRulePostRequestData`, required): Array of policy_rule objects related to the policy
  - `remediationGuidance` (string, required)
  - `severity` (`PolicySeverity`, required)
  - `type` (`PolicyType`, required)
  - `unifiedPolicyId` (string)
  - `usingSystemAssetGroups` (boolean, required)
- `PublicAPIErrorResponse` (object)
  - `err_msg` (string, required): The error message
  - `metadata` (`PublicAPIErrorMetadata`, required)
- `Code` (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
  - (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
- `EvaluationMode` (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
  - (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
- `EvaluationStage` (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
  - (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
- `PolicyRulePostRequestData` (object): The schema of policy_rule object
  - The schema of policy_rule object
  - `action` (`PolicyAction`, required)
  - `rule_id` (string, required)
  - `severity` (`PolicySeverity`, required)
  - `user_remediation_guidance` (string, required)
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
- `PolicyType` (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
  - (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
- `PublicAPIErrorMetadata` (object): Details for the PublicAPIError
  - Details for the PublicAPIError
  - `code` (`Code`, required)

## Get CWP Policies (v1)

[only XSIAM]

> Cloud Workload Policies help you prevent and manage security violations in your cloud runtime instances. They enable you to apply detection logic to specific asset groups at the desired SDLC stage, and define what action needs to be taken if the conditions are met.\
> \
> Get all CWP policies of the given type. Default behavior is all.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Cloud Workload Policies help you prevent and manage security violations in your cloud runtime instances. They enable you to apply detection logic to specific asset groups at the desired SDLC stage, and define what action needs to be taken if the conditions are met.\
> \
> Get all CWP policies of the given type. Default behavior is all.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on or the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Cloud Workload Policies help you prevent and manage security violations in your cloud runtime instances. They enable you to apply detection logic to specific asset groups at the desired SDLC stage, and define what action needs to be taken if the conditions are met.\
> \
> Get all CWP policies of the given type. Default behavior is all.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Policies`

**GET** `/public_api/v1/cwp/policies` (getCwpPolicies)
Query parameters: `types` (array of `PolicyType`): The policy type
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Success
  - `GetPoliciesResponse`
- 400: Client error
  - `PublicAPIErrorResponse`
- 500: Service had unexpected internal error
  - `PublicAPIErrorResponse`

Schemas:
- `PolicyType` (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
  - (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
- `GetPoliciesResponse` (array of `PolicyData`): The response you get when calling the `get policies` path
  - (array of `PolicyData`): The response you get when calling the `get policies` path
- `PublicAPIErrorResponse` (object)
  - `err_msg` (string, required): The error message
  - `metadata` (`PublicAPIErrorMetadata`, required)
- `Code` (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
  - (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
- `EvaluationMode` (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
  - (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
- `EvaluationStage` (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
  - (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
- `PolicyData` (object): The schema of a policy
  - The schema of a policy
  - `action` (`PolicyAction`, required)
  - `assetGroups` (array of string)
  - `assetGroupsIDs` (array of integer, required)
  - `assetScope` (string byte)
  - `condition` (string byte, required): The `condition` field is only required for non-compliance policies.
  - `createdAt` (string date-time)
  - `createdBy` (string)
  - `description` (string, required)
  - `disabled` (boolean)
  - `evaluationModes` (array of `EvaluationMode`)
  - `evaluationStage` (`EvaluationStage`, required)
  - `exception` (string byte)
  - `id` (string)
  - `missingInformationAction` (`PolicyAction`, required)
  - `modifiedAt` (string date-time)
  - `name` (string, required)
  - `remediationGuidance` (string)
  - `revision` (integer)
  - `rulesIds` (array of string, required): The UUIDs of the rules that define the condition The `rulesIds` field is only required for non-compliance policies.
  - `severity` (`PolicySeverity`, required)
  - `type` (`PolicyType`, required)
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
- `PublicAPIErrorMetadata` (object): Details for the PublicAPIError
  - Details for the PublicAPIError
  - `code` (`Code`, required)

## Add CWP Policies (v1)

[only XSIAM]

> Add CWP policy instances.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Add CWP policy instances.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on or the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Add CWP policy instances.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Policies`

**POST** `/public_api/v1/cwp/policies` (postCwpPolicies)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Policy to add.:
- `PolicyData`
Responses:
- 201: Success
  - `id` (string)
- 400: Client error
  - `PublicAPIErrorResponse`
- 500: Service had unexpected internal error
  - `PublicAPIErrorResponse`

Schemas:
- `PolicyData` (object): The schema of a policy
  - The schema of a policy
  - `action` (`PolicyAction`, required)
  - `assetGroups` (array of string)
  - `assetGroupsIDs` (array of integer, required)
  - `assetScope` (string byte)
  - `condition` (string byte, required): The `condition` field is only required for non-compliance policies.
  - `createdAt` (string date-time)
  - `createdBy` (string)
  - `description` (string, required)
  - `disabled` (boolean)
  - `evaluationModes` (array of `EvaluationMode`)
  - `evaluationStage` (`EvaluationStage`, required)
  - `exception` (string byte)
  - `id` (string)
  - `missingInformationAction` (`PolicyAction`, required)
  - `modifiedAt` (string date-time)
  - `name` (string, required)
  - `remediationGuidance` (string)
  - `revision` (integer)
  - `rulesIds` (array of string, required): The UUIDs of the rules that define the condition The `rulesIds` field is only required for non-compliance policies.
  - `severity` (`PolicySeverity`, required)
  - `type` (`PolicyType`, required)
- `PublicAPIErrorResponse` (object)
  - `err_msg` (string, required): The error message
  - `metadata` (`PublicAPIErrorMetadata`, required)
- `Code` (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
  - (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
- `EvaluationMode` (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
  - (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
- `EvaluationStage` (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
  - (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
- `PolicyType` (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
  - (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
- `PublicAPIErrorMetadata` (object): Details for the PublicAPIError
  - Details for the PublicAPIError
  - `code` (`Code`, required)

## Get a CWP Policy by ID (v1)

[only XSIAM]

> Get a CWP policy by its ID.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Get a CWP policy by its ID.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on or the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Get a CWP policy by its ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Policies`

**GET** `/public_api/v1/cwp/policies/{id}` (getCwpPoliciesId)
Path parameters: `id` (string, required)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Success
  - `PolicyData`
- 404: Policy ID not found
  - `PublicAPIErrorResponse`
- 500: Service had unexpected internal error
  - `PublicAPIErrorResponse`

Schemas:
- `PolicyData` (object): The schema of a policy
  - The schema of a policy
  - `action` (`PolicyAction`, required)
  - `assetGroups` (array of string)
  - `assetGroupsIDs` (array of integer, required)
  - `assetScope` (string byte)
  - `condition` (string byte, required): The `condition` field is only required for non-compliance policies.
  - `createdAt` (string date-time)
  - `createdBy` (string)
  - `description` (string, required)
  - `disabled` (boolean)
  - `evaluationModes` (array of `EvaluationMode`)
  - `evaluationStage` (`EvaluationStage`, required)
  - `exception` (string byte)
  - `id` (string)
  - `missingInformationAction` (`PolicyAction`, required)
  - `modifiedAt` (string date-time)
  - `name` (string, required)
  - `remediationGuidance` (string)
  - `revision` (integer)
  - `rulesIds` (array of string, required): The UUIDs of the rules that define the condition The `rulesIds` field is only required for non-compliance policies.
  - `severity` (`PolicySeverity`, required)
  - `type` (`PolicyType`, required)
- `PublicAPIErrorResponse` (object)
  - `err_msg` (string, required): The error message
  - `metadata` (`PublicAPIErrorMetadata`, required)
- `Code` (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
  - (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
- `EvaluationMode` (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
  - (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
- `EvaluationStage` (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
  - (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
- `PolicyType` (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
  - (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
- `PublicAPIErrorMetadata` (object): Details for the PublicAPIError
  - Details for the PublicAPIError
  - `code` (`Code`, required)

## Update a CWP Policy by ID (v1)

[only XSIAM]

> Update a CWP policy by its ID.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Update a CWP policy by its ID.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on or the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Update a CWP policy by its ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Policies`

**PUT** `/public_api/v1/cwp/policies/{id}` (putCwpPoliciesId)
Path parameters: `id` (string, required): The policy ID to delete
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json; charset=UTF-8, required): policy object to update. Policy ID is mandatory. Revision will be auto-incremented. All other data fields in the request will be updated. If a data field is not present, it is considered as filled with the default value and will be updated with the default.:
- `PolicyData`
Responses:
- 204: Success
- 400: Client error
  - `PublicAPIErrorResponse`
- 404: Policy ID not found
  - `PublicAPIErrorResponse`
- 500: Service had unexpected internal error
  - `PublicAPIErrorResponse`

Schemas:
- `PolicyData` (object): The schema of a policy
  - The schema of a policy
  - `action` (`PolicyAction`, required)
  - `assetGroups` (array of string)
  - `assetGroupsIDs` (array of integer, required)
  - `assetScope` (string byte)
  - `condition` (string byte, required): The `condition` field is only required for non-compliance policies.
  - `createdAt` (string date-time)
  - `createdBy` (string)
  - `description` (string, required)
  - `disabled` (boolean)
  - `evaluationModes` (array of `EvaluationMode`)
  - `evaluationStage` (`EvaluationStage`, required)
  - `exception` (string byte)
  - `id` (string)
  - `missingInformationAction` (`PolicyAction`, required)
  - `modifiedAt` (string date-time)
  - `name` (string, required)
  - `remediationGuidance` (string)
  - `revision` (integer)
  - `rulesIds` (array of string, required): The UUIDs of the rules that define the condition The `rulesIds` field is only required for non-compliance policies.
  - `severity` (`PolicySeverity`, required)
  - `type` (`PolicyType`, required)
- `PublicAPIErrorResponse` (object)
  - `err_msg` (string, required): The error message
  - `metadata` (`PublicAPIErrorMetadata`, required)
- `Code` (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
  - (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
- `EvaluationMode` (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
  - (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
- `EvaluationStage` (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
  - (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
- `PolicyType` (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
  - (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
- `PublicAPIErrorMetadata` (object): Details for the PublicAPIError
  - Details for the PublicAPIError
  - `code` (`Code`, required)

## Delete a CWP Policy by ID (v1)

[only XSIAM]

> Delete a CWP policy by its ID.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Delete a CWP policy by its ID.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on or the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Delete a CWP policy by its ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Policies`

**DELETE** `/public_api/v1/cwp/policies/{id}` (deleteCwpPoliciesId)
Query parameters: `closeIssues` (boolean): If set, will trigger issue closing of issues opened by the deleted policy
Path parameters: `id` (string, required): The policy ID to delete
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 204: Success
- 400: Client error
  - `PublicAPIErrorResponse`
- 404: Policy ID not found
  - `PublicAPIErrorResponse`
- 500: Service had unexpected internal error
  - `PublicAPIErrorResponse`

Schemas:
- `PublicAPIErrorResponse` (object)
  - `err_msg` (string, required): The error message
  - `metadata` (`PublicAPIErrorMetadata`, required)
- `Code` (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
  - (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
- `PublicAPIErrorMetadata` (object): Details for the PublicAPIError
  - Details for the PublicAPIError
  - `code` (`Code`, required)
