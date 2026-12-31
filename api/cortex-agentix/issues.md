# Issues
Applies to: AGENTIX
Other versions: CLOUD `../issues-apis/issues~cloud.md`; XDR `../issues-apis/issues~xdr.md`; XSIAM `../issues-apis/issues.md`
src: agentix-api/cortex-agentix/issues

APIs for managing issues

## Create a new issue

> This endpoint allows users to create a new issue by providing the necessary details. \
> \*\*Users can only create one issue at a time.\*\*\
> \- The request must include the following required fields:\
>   \- \`name\`\
>   \- \`description\`\
>   \- \`observation\_time\`\
>   \- \`domain\`\
>   \- \`category\`

Server: `https://api-{{fqdn}}`

Tag `Issues`

**POST** `/public_api/v1/issue` (createIssue)
This endpoint allows users to create a new issue by providing the necessary details. **Users can only create one issue at a time.** - The request must include the following required fields: - `name` - `description` - `observation_time` - `domain` - `category`
Request body (application/json, required):
- `request_data` (object)
  - `issue` (`CreateIssue`)
Responses:
- 202: Issue created successfully
  - `detection_method` (string)
  - `external_id` (string)
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `CreateIssue` (object)
  - `asset_ids` (array of string)
  - `assigned_to` (string)
  - `assigned_to_pretty` (string)
  - `category` (string, required)
  - `custom_fields` (object)
  - `description` (string, required)
  - `domain` (string, required)
  - `extended_description` (string)
  - `impact` (string)
  - `is_excluded` (boolean)
  - `is_starred` (boolean)
  - `mitre_tactics` (array of string)
  - `mitre_techniques` (array of string)
  - `name` (string, required)
  - `normalized_fields` (`NormalizedFields`)
  - `observation_time` (integer int64, required)
  - `owner` (string)
  - `severity` (string, required, enum: INFO, LOW, MEDIUM, HIGH, CRITICAL)
  - `tags` (array of string)
  - `type` (string)
- `NormalizedFields` (object)
  - `xdm.application_protocol` (string)
  - `xdm.cloud.function.id` (string)
  - `xdm.cloud.function.name` (string)
  - `xdm.cloud.function.request_id` (string)
  - `xdm.cloud.function.runtime` (string)
  - `xdm.cloud.function.version` (string)
  - `xdm.cloud.project` (string)
  - `xdm.cloud.project_id` (string)
  - `xdm.cloud.provider` (string)
  - `xdm.cloud.region` (string)
  - `xdm.domain` (string)
  - `xdm.email.attachment.filename` (string)
  - `xdm.email.attachment.sha256` (string)
  - `xdm.email.sender` (string)
  - `xdm.event.type` (string)
  - `xdm.file.filename` (string)
  - `xdm.file.group_id` (string)
  - `xdm.file.group_name` (string)
  - `xdm.file.last_modified` (integer)
  - `xdm.file.metadata_change_time` (integer)
  - `xdm.file.owner_id` (string)
  - `xdm.file.owner_name` (string)
  - `xdm.file.path` (string)
  - `xdm.file.permissions.group` (array of string)
  - `xdm.file.permissions.others` (array of string)
  - `xdm.file.permissions.owner` (array of string)
  - `xdm.file.position.end.character` (integer)
  - `xdm.file.position.end.line` (integer)
  - `xdm.file.position.start.character` (integer)
  - `xdm.file.position.start.line` (integer)
  - `xdm.file.sha256` (string)
  - `xdm.file.size` (integer)
  - `xdm.malware.layer_id` (string)
  - `xdm.malware.verdict` (string)
  - `xdm.malware.virus_total_link` (string)
  - `xdm.observer.name` (string)
  - `xdm.observer.sub_type` (string)
  - `xdm.observer.type` (string)
  - `xdm.observer.unique_identifier` (string)
  - `xdm.secret.layer_id` (string)
  - `xdm.secret.secret_type` (string)
  - `xdm.secret.snippet` (string)
  - `xdm.secret.unique_identifier` (string)
  - `xdm.software_package.dependency_type` (string)
  - `xdm.software_package.installation_type` (string)
  - `xdm.software_package.language` (string)
  - `xdm.software_package.layer_id` (string)
  - `xdm.software_package.package_manager` (string)
  - `xdm.software_package.purl` (string)
  - `xdm.software_package.type` (string)
  - `xdm.software_package.version` (string)
  - `xdm.source.agent.identifier` (string)
  - `xdm.source.agent.installation_id` (string)
  - `xdm.source.host.fqdn` (string)
  - `xdm.source.host.hostname` (string)
  - `xdm.source.host.ipv4_addresses` (array of string)
  - `xdm.source.host.os_family` (string)
  - `xdm.source.identity.username` (string)
  - `xdm.source.ipv4` (string)
  - `xdm.source.location.country` (string)
  - `xdm.source.process.causality_id` (string)
  - `xdm.source.process.command_line` (string)
  - `xdm.source.process.executable.filename` (string)
  - `xdm.source.process.executable.path` (string)
  - `xdm.source.process.executable.sha256` (string)
  - `xdm.source.process.executable.signature_status` (string)
  - `xdm.source.process.name` (string)
  - `xdm.target.agent.identifier` (string)
  - `xdm.target.file.filename` (string)
  - `xdm.target.file.sha256` (string)
  - `xdm.target.host.hostname` (string)
  - `xdm.target.host.ipv4_addresses` (array of string)
  - `xdm.target.host.ipv6_addresses` (array of string)
  - `xdm.target.identity.username` (string)
  - `xdm.target.ipv4` (array of string)
  - `xdm.target.ipv6` (array of string)
  - `xdm.target.location.country` (string)
  - `xdm.target.module.filename` (string)
  - `xdm.target.module.sha256` (string)
  - `xdm.target.port` (integer)
  - `xdm.target.process.command_line` (string)
  - `xdm.target.process.executable.filename` (string)
  - `xdm.target.process.executable.path` (array of string)
  - `xdm.target.process.executable.sha256` (string)
  - `xdm.target.process.executable.signature_status` (string)
  - `xdm.target.process.executable.signer` (array of string)
  - `xdm.target.process.name` (string)
  - `xdm.target.registry.data` (string)
  - `xdm.target.registry.key` (string)
  - `xdm.target.registry.value` (string)
  - `xdm.target.url` (string)
  - `xdm.url` (string)
  - `xdm.vulnerability.cve_id` (string)
  - `xdm.vulnerability.cve_risk_factors` (array of string)
  - `xdm.vulnerability.cvss_score` (number float)
  - `xdm.vulnerability.cvss_vector` (string)
  - `xdm.vulnerability.fix_versions` (array of string)
  - `xdm.vulnerability.severity` (string, enum: INFO, LOW, MEDIUM, HIGH, CRITICAL)

## Retrieve issues based on filters

> This endpoint retrieves a list of issues that match the specified filter criteria. It supports filtering by \`issue\_id\`, \`external\_id\`, \`detection\_method\`, \`domain\`, \`source\`, \`severity\`, and \`\_insert\_time\`, along with sorting and pagination.\
> \
> Request Body:\
> \- \`request\_data\`: Object containing filter criteria\
>   \- \`filters\`: Array of filter objects\
>     \- \`field\`: String (enum: 'issue\_id', 'external\_id', 'detection\_method', 'domain', 'severity', '\_insert\_time', 'status')\
>     \- \`operator\`: String (enum: 'in', 'gte', 'lte')\
>     \- \`value\`: Array of integers/strings or single integer\
> \- \`search\_from\`: Integer (default: 0) - Starting index for pagination\
> \- \`search\_to\`: Integer (default: 100) - Ending index for pagination\
> \- \`sort\`: Object for sorting results\
>   \- \`field\`: String (enum: '\_insert\_time', 'severity', 'issue\_id')\
>   \- \`keyword\`: String (enum: 'asc', 'desc') - Sort order\
> \- \`include\_fields\`: Array of strings (enum: 'normalized\_fields', 'custom\_fields', default: \[]) - Fields to include in response

Server: `https://api-{{fqdn}}`

Tag `Issues`

**POST** `/public_api/v1/issue/search` (getIssues)
This endpoint retrieves a list of issues that match the specified filter criteria. It supports filtering by `issue_id`, `external_id`, `detection_method`, `domain`, `source`, `severity`, and `_insert_time`, along with sorting and pagination. Request Body: - `request_data`: Object containing filter criteria - `filters`: Array of filter objects - `field`: String (enum: 'issue_id', 'external_id', 'detection_method', 'domain', 'severity', '_insert_time', 'status') - `operator`: String (enum: 'in', 'gte', 'lte') - `value`: Array of integers/strings or single integer - `search_from`: Integer (default: 0) - Starting index for pagination - `search_to`: Integer (default: 100) - Ending index for pagination - `sort`: Object for sorting results - `field`: String (enum: '_insert_time', 'severity', 'issue_id') - `keyword`: String (enum: 'asc', 'desc') - Sort order - `include_fields`: Array of strings (enum: 'normalized_fields', 'custom_fields', default: []) - Fields to include in response
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (object)
  - `filters` (array of object)
    - `field` (string, enum: issue_id, external_id, detection_method, domain, severity, _insert_time, status): Specifies the field to filter issues by.
    - `operator` (string, enum: in, gte, lte): Comparison operator to use with the filter.
    - `value` (): Value(s) for filtering the issues.
      - oneOf:
        - (array of integer)
        - (array of string)
        - (integer)
      - (): Value(s) for filtering the issues.
  - `include_fields` (array of string, items enum: normalized_fields, custom_fields): A list of fields to include in the response. - `normalized_fields`: Includes normalized fields in the response. - `custom_fields`: Includes custom user-defined fields in the response. - By default these fields will not be part of response payload.
  - `search_from` (integer): Starting index for pagination.
  - `search_to` (integer): Ending index for pagination.
  - `sort` (object)
    - `field` (string, enum: id, severity, observation_time)
    - `keyword` (string, enum: asc, desc): Sort order (ascending or descending).
Responses:
- 200: Successful response with issues
  - `reply` (object)
    - `issues` (array of `Issue`)
    - `result_count` (integer)
    - `total_count` (integer)
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `Issue` (object)
  - `_insert_time` (string date-time)
  - `asset_ids` (array of string)
  - `assigned_to` (string)
  - `assigned_to_pretty` (string)
  - `category` (string)
  - `custom_fields` (object)
  - `description` (string)
  - `detection_method` (string)
  - `detection_rule_id` (string)
  - `domain` (string)
  - `extended_description` (string)
  - `external_id` (string)
  - `finding_ids` (array of string)
  - `impact` (string)
  - `is_excluded` (boolean)
  - `is_starred` (boolean)
  - `issue_id` (integer)
  - `last_modified` (integer int64)
  - `mitre_tactics` (array of string)
  - `mitre_techniques` (array of string)
  - `name` (string)
  - `normalized_fields` (`NormalizedFields`)
  - `observation_time` (integer int64)
  - `owner` (string)
  - `remediation` (string)
  - `resolution_time` (integer int64)
  - `severity` (string, enum: INFO, LOW, MEDIUM, HIGH, CRITICAL)
  - `status` (string, enum: New, In Progress, Resolved)
  - `status_resolution_comment` (string)
  - `status_resolution_reason` (string, enum: RESOLVED_KNOWN_ISSUE, RESOLVED_DUPLICATE, RESOLVED_FALSE_POSITIVE, RESOLVED_OTHER, RESOLVED_TRUE_POSITIVE, RESOLVED_SECURITY_TESTING, RESOLVED_FIXED, RESOLVED_DISMISSED)
  - `tags` (array of string)
  - `type` (string)
- `NormalizedFields` (object)
  - `xdm.application_protocol` (string)
  - `xdm.cloud.function.id` (string)
  - `xdm.cloud.function.name` (string)
  - `xdm.cloud.function.request_id` (string)
  - `xdm.cloud.function.runtime` (string)
  - `xdm.cloud.function.version` (string)
  - `xdm.cloud.project` (string)
  - `xdm.cloud.project_id` (string)
  - `xdm.cloud.provider` (string)
  - `xdm.cloud.region` (string)
  - `xdm.domain` (string)
  - `xdm.email.attachment.filename` (string)
  - `xdm.email.attachment.sha256` (string)
  - `xdm.email.sender` (string)
  - `xdm.event.type` (string)
  - `xdm.file.filename` (string)
  - `xdm.file.group_id` (string)
  - `xdm.file.group_name` (string)
  - `xdm.file.last_modified` (integer)
  - `xdm.file.metadata_change_time` (integer)
  - `xdm.file.owner_id` (string)
  - `xdm.file.owner_name` (string)
  - `xdm.file.path` (string)
  - `xdm.file.permissions.group` (array of string)
  - `xdm.file.permissions.others` (array of string)
  - `xdm.file.permissions.owner` (array of string)
  - `xdm.file.position.end.character` (integer)
  - `xdm.file.position.end.line` (integer)
  - `xdm.file.position.start.character` (integer)
  - `xdm.file.position.start.line` (integer)
  - `xdm.file.sha256` (string)
  - `xdm.file.size` (integer)
  - `xdm.malware.layer_id` (string)
  - `xdm.malware.verdict` (string)
  - `xdm.malware.virus_total_link` (string)
  - `xdm.observer.name` (string)
  - `xdm.observer.sub_type` (string)
  - `xdm.observer.type` (string)
  - `xdm.observer.unique_identifier` (string)
  - `xdm.secret.layer_id` (string)
  - `xdm.secret.secret_type` (string)
  - `xdm.secret.snippet` (string)
  - `xdm.secret.unique_identifier` (string)
  - `xdm.software_package.dependency_type` (string)
  - `xdm.software_package.installation_type` (string)
  - `xdm.software_package.language` (string)
  - `xdm.software_package.layer_id` (string)
  - `xdm.software_package.package_manager` (string)
  - `xdm.software_package.purl` (string)
  - `xdm.software_package.type` (string)
  - `xdm.software_package.version` (string)
  - `xdm.source.agent.identifier` (string)
  - `xdm.source.agent.installation_id` (string)
  - `xdm.source.host.fqdn` (string)
  - `xdm.source.host.hostname` (string)
  - `xdm.source.host.ipv4_addresses` (array of string)
  - `xdm.source.host.os_family` (string)
  - `xdm.source.identity.username` (string)
  - `xdm.source.ipv4` (string)
  - `xdm.source.location.country` (string)
  - `xdm.source.process.causality_id` (string)
  - `xdm.source.process.command_line` (string)
  - `xdm.source.process.executable.filename` (string)
  - `xdm.source.process.executable.path` (string)
  - `xdm.source.process.executable.sha256` (string)
  - `xdm.source.process.executable.signature_status` (string)
  - `xdm.source.process.name` (string)
  - `xdm.target.agent.identifier` (string)
  - `xdm.target.file.filename` (string)
  - `xdm.target.file.sha256` (string)
  - `xdm.target.host.hostname` (string)
  - `xdm.target.host.ipv4_addresses` (array of string)
  - `xdm.target.host.ipv6_addresses` (array of string)
  - `xdm.target.identity.username` (string)
  - `xdm.target.ipv4` (array of string)
  - `xdm.target.ipv6` (array of string)
  - `xdm.target.location.country` (string)
  - `xdm.target.module.filename` (string)
  - `xdm.target.module.sha256` (string)
  - `xdm.target.port` (integer)
  - `xdm.target.process.command_line` (string)
  - `xdm.target.process.executable.filename` (string)
  - `xdm.target.process.executable.path` (array of string)
  - `xdm.target.process.executable.sha256` (string)
  - `xdm.target.process.executable.signature_status` (string)
  - `xdm.target.process.executable.signer` (array of string)
  - `xdm.target.process.name` (string)
  - `xdm.target.registry.data` (string)
  - `xdm.target.registry.key` (string)
  - `xdm.target.registry.value` (string)
  - `xdm.target.url` (string)
  - `xdm.url` (string)
  - `xdm.vulnerability.cve_id` (string)
  - `xdm.vulnerability.cve_risk_factors` (array of string)
  - `xdm.vulnerability.cvss_score` (number float)
  - `xdm.vulnerability.cvss_vector` (string)
  - `xdm.vulnerability.fix_versions` (array of string)
  - `xdm.vulnerability.severity` (string, enum: INFO, LOW, MEDIUM, HIGH, CRITICAL)

## Update existing issue

> Update an existing issue in the system. \*\*Users can only update one issue at a time.\*\*  \
> \- At least one of the following fields is \*\*mandatory\*\*:  \
>   \- severity\
>   \- status

Server: `https://api-{{fqdn}}`

Tag `Issues`

**POST** `/public_api/v1/issue/{issue-id}` (updateIssue)
Update an existing issue in the system. **Users can only update one issue at a time.** - At least one of the following fields is **mandatory**: - severity - status
Path parameters: `issue-id` (integer, required): Numeric ID of the user to get
Request body (application/json, required):
- `request_data` (object)
  - `update_data` (`UpdateIssue`)
Responses:
- 204: Issues updated successfully
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `UpdateIssue` (object)
  - `severity` (string, required, enum: INFO, LOW, MEDIUM, HIGH, CRITICAL)
  - `status` (string, required, enum: New, In Progress, Resolved)
  - `status_resolution_comment` (string)
  - `status_resolution_reason` (string, enum: RESOLVED_KNOWN_ISSUE, RESOLVED_DUPLICATE, RESOLVED_FALSE_POSITIVE, RESOLVED_OTHER, RESOLVED_TRUE_POSITIVE, RESOLVED_SECURITY_TESTING, RESOLVED_FIXED, RESOLVED_DISMISSED)

## Create a new issue exception

> This endpoint allows users to create a new issue exception by providing the necessary details.\
> \*\*Users can only create one exception at a time.\*\*\
> \- The request must include the following required fields:\
>   \- \`name\`\
>   \- \`rule\`\
>   \- \`justification\_text\`\
>   \- \`justification\_category\`\
>   \- \`expiration\_ts\`\
>   \- \`approver\_email\`\
> \
> \- Optional fields:\
>   \- \`external\_exception\_id\`\
> \
> If the tenant has approval required enabled, the \`approver\_email\` field is mandatory and the exception will be created with \`Pending Status\` status. Otherwise, the exception is \`Self Approved\` automatically.\
> \
> The \`requestor\_name\` and \`requestor\_email\` fields are automatically populated from the API key context.\
> \
> \*\*Required permission:\*\* \`Exception Management Admin View/Edit\`, \`Exception Approver Admin View/Edit\`\
> \
> For the complete list of fields you can use as \`SEARCH\_FIELD\` in the \`rule\` parameter, see \[Issue exception supported fields]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/issues-apis/issues-papi-tables#supported-fields-for-issue-exception-filters).\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

Server: `https://api-{{fqdn}}`

Tag `Issues`

**POST** `/public_api/v1/issue_exceptions/` (createIssueException)
This endpoint allows users to create a new issue exception by providing the necessary details. **Users can only create one exception at a time.** - The request must include the following required fields: - `name` - `rule` - `justification_text` - `justification_category` - `expiration_ts` - `approver_email` - Optional fields: - `external_exception_id` If the tenant has approval required enabled, the `approver_email` field is mandatory and the exception will be created with `Pending Status` status. Otherwise, the exception is `Self Approved` automatically. The `requestor_name` and `requestor_email` fields are automatically populated from the API key context. **Required permission:** `Exception Management Admin View/Edit`, `Exception Approver Admin View/Edit` For the complete list of fields you can use as `SEARCH_FIELD` in the `rule` parameter, see [Issue exception supported fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/issues-apis/issues-papi-tables#supported-fields-for-issue-exception-filters). Required license: **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (`CreateIssueException`)
Responses:
- 200: Exception created successfully
  - `reply` (object)
    - `exception_id` (integer): ID of the newly created exception
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `CreateIssueException` (object): Request data for creating a new issue exception.
  - Request data for creating a new issue exception.
  - `approval_justification` (string): Free-text justification explaining why this exception is approved or rejected
  - `approver_email` (string, required): Email of the designated approver. Required when the tenant has approval workflow enabled. Must match a registered approver.
  - `expiration_ts` (string date-time, required): Expiration date/time for the exception. Accepts ISO 8601 date-time or date-only format. Date-only values are normalized to end-of-day UTC (23:59:59).
  - `external_exception_id` (string): Optional external tracking ID for the exception
  - `justification_category` (string, required, enum: COMPENSATING_CONTROL, PLANNED_REMEDIATION, RISK_ACCEPTED, VENDOR_DEPENDENCY): Category of justification for the exception
  - `justification_text` (string, required): Free-text justification explaining why this exception is needed
  - `name` (string, required): Human-readable name for the exception
  - `rule` (string, required): JSON-encoded filter rule defining which issues this exception applies to. Uses the standard Cortex filter format with `AND`/`OR` structure. The value of each `SEARCH_FIELD` must be one of the supported field names — see [Issue exception supported fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/issues-apis/issues-papi-tables#supported-fields-for-issue-exception-filters) for the complete list.

## Disable an issue exception

> This endpoint allows users to disable an existing issue exception. This will trigger a reversion scan to restore matching issues that were previously suppressed by this exception. \*\*A disabled exception cannot be reactivated.\*\*\
> \
> \*\*Required permission:\*\* \`Exception Management Admin View/Edit\`, \`Exception Approver Admin View/Edit\`\
> \
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

Server: `https://api-{{fqdn}}`

Tag `Issues`

**POST** `/public_api/v1/issue_exceptions/disable/` (disableIssueException)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (object)
  - `exception_id` (integer, required): ID of the issue exception to disable
Responses:
- 200: Exception disabled successfully
  - `reply` (object)
    - `rows_affected` (integer): Number of database rows affected
    - `status` (string): New status of the exception
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

## Retrieve issue exceptions based on filters

> This endpoint retrieves a list of issue exceptions that match the specified filter criteria. It supports filtering along with sorting and pagination. \
> \
> \*\*Required permission:\*\* \`Exception Management Admin View\`, \`Exception Approver Admin View\`\
> \
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

Server: `https://api-{{fqdn}}`

Tag `Issues`

**POST** `/public_api/v1/issue_exceptions/search/` (searchIssueExceptions)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `filters` (object): Filter criteria using AND/OR structure. Each filter condition contains SEARCH_FIELD, SEARCH_TYPE, and SEARCH_VALUE.
    - `SEARCH_FIELD` (string, enum: EXCEPTION_ID, EXTERNAL_EXCEPTION_ID, NAME, STATUS, EXPIRATION_TS, IMPACTED_ISSUES_COUNT, BACKWARD_SCAN_STATUS, JUSTIFICATION_CATEGORY, REQUESTOR_NAME, APPROVER_NAME, CREATED_TS, APPROVAL_TS, JUSTIFICATION_TEXT, APPROVAL_JUSTIFICATION, REQUESTOR_EMAIL, APPROVER_EMAIL): String that identifies the exception field the filter is matching.
    - `SEARCH_TYPE` (string, enum: EQ, NEQ, GTE, LTE, GT, LT, IN, CONTAINS, CONTAINS_NOT): Identifies the comparison operator to use for this filter. The following list shows which operators can be used for each filter field: - **EQ** / **NEQ** - use with all fields - **GTE** / **LTE** / **GT** / **LT** - use with `EXCEPTION_ID`, `EXPIRATION_TS`, `IMPACTED_ISSUES_COUNT`, `CREATED_TS`, `APPROVAL_TS` - **IN** - use with `EXCEPTION_ID`, `STATUS`, `BACKWARD_SCAN_STATUS`, `JUSTIFICATION_CATEGORY` - **CONTAINS** / **CONTAINS_NOT** — use with `EXTERNAL_EXCEPTION_ID`, `NAME`, `REQUESTOR_NAME`, `APPROVER_NAME`, `JUSTIFICATION_TEXT`, `APPROVAL_JUSTIFICATION`, `REQUESTOR_EMAIL`, `APPROVER_EMAIL`
    - `SEARCH_VALUE` (): Value that this filter must match. The contents of this field will differ depending on the field that you specified for this filter: - EXCEPTION_ID — Integer, e.g. `1`, `42` - EXTERNAL_EXCEPTION_ID — String, e.g. `"EXT-001"` - NAME — String, e.g. `"CVE Exception"` - STATUS — String. Values are: `APPROVED`, `DISABLED`, `EXPIRED`, `NO_DECISION_MADE`, `PENDING_DECISION`, `REJECTED`, `SELF_APPROVED` - EXPIRATION_TS — Epoch milliseconds, e.g. `1712448000000` - IMPACTED_ISSUES_COUNT — Integer, e.g. `0`, `10`, `100` - BACKWARD_SCAN_STATUS — String. Values are: `COMPLETED`, `FAILED`, `IN_PROGRESS`, `PENDING` - JUSTIFICATION_CATEGORY — String. Values are: `COMPENSATING_CONTROL`, `PLANNED_REMEDIATION`, `RISK_ACCEPTED`, `VENDOR_DEPENDENCY` - REQUESTOR_NAME — String, e.g. `"John Doe"` - APPROVER_NAME — String, e.g. `"Jane Smith"` - CREATED_TS — Epoch milliseconds, e.g. `1712448000000` - APPROVAL_TS — Epoch milliseconds, e.g. `1712448000000` - JUSTIFICATION_TEXT — String, e.g. `"Risk accepted per policy"` - APPROVAL_JUSTIFICATION — String, e.g. `"Approved by security team"` - REQUESTOR_EMAIL — String, e.g. `"john@example.com"` - APPROVER_EMAIL — String, e.g. `"jane@example.com"`
      - oneOf:
        - (string)
        - (integer)
        - (array of string)
      - (): Value that this filter must match. The contents of this field will differ depending on the field that you specified for this filter: - EXCEPTION_ID — Integer, e.g. `1`, `42` - EXTERNAL_EXCEPTION_ID — String, e.g. `"EXT-001"` - NAME — String, e.g. `"CVE Exception"` - STATUS — String. Values are: `APPROVED`, `DISABLED`, `EXPIRED`, `NO_DECISION_MADE`, `PENDING_DECISION`, `REJECTED`, `SELF_APPROVED` - EXPIRATION_TS — Epoch milliseconds, e.g. `1712448000000` - IMPACTED_ISSUES_COUNT — Integer, e.g. `0`, `10`, `100` - BACKWARD_SCAN_STATUS — String. Values are: `COMPLETED`, `FAILED`, `IN_PROGRESS`, `PENDING` - JUSTIFICATION_CATEGORY — String. Values are: `COMPENSATING_CONTROL`, `PLANNED_REMEDIATION`, `RISK_ACCEPTED`, `VENDOR_DEPENDENCY` - REQUESTOR_NAME — String, e.g. `"John Doe"` - APPROVER_NAME — String, e.g. `"Jane Smith"` - CREATED_TS — Epoch milliseconds, e.g. `1712448000000` - APPROVAL_TS — Epoch milliseconds, e.g. `1712448000000` - JUSTIFICATION_TEXT — String, e.g. `"Risk accepted per policy"` - APPROVAL_JUSTIFICATION — String, e.g. `"Approved by security team"` - REQUESTOR_EMAIL — String, e.g. `"john@example.com"` - APPROVER_EMAIL — String, e.g. `"jane@example.com"`
  - `search_from` (integer, default `0`): Starting index for pagination.
  - `search_to` (integer, default `100`): Ending index for pagination.
  - `sort` (object): Sort configuration
    - `FIELD` (string): Field name to sort by
    - `ORDER` (string, enum: ASC, DESC): Sort direction
Responses:
- 200: Exceptions retrieved successfully
  - `reply` (object)
    - `exceptions` (array of `IssueException`): List of matching exception objects
    - `filter_count` (integer): Number of exceptions matching the applied filters
    - `total_count` (integer): Total number of exceptions (ignoring filters)
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `IssueException` (object): Full issue exception object as returned by the public API
  - Full issue exception object as returned by the public API
  - `approval_justification` (string): Approval decision justification
  - `approval_ts` (string date-time): Approval decision timestamp
  - `approver_email` (string): Email of the assigned approver
  - `approver_name` (string): Name of the assigned approver
  - `backward_scan_status` (string, enum: COMPLETED, FAILED, IN_PROGRESS, PENDING): Status of backward scan
  - `backward_scan_ts` (string date-time): Timestamp of the last backward scan
  - `created_ts` (string date-time): Creation timestamp
  - `exception_id` (integer): Auto-incremented exception ID
  - `expiration_ts` (string date-time): Exception expiration timestamp
  - `external_exception_id` (string): External tracking ID
  - `impacted_issues_count` (integer): Number of issues impacted by this exception
  - `justification_category` (string, enum: COMPENSATING_CONTROL, PLANNED_REMEDIATION, RISK_ACCEPTED, VENDOR_DEPENDENCY): Justification category
  - `justification_text` (string): Justification text
  - `modified_ts` (string date-time): Last modification timestamp
  - `name` (string): Exception name
  - `pretty_rule` (string): Human-readable representation of the rule
  - `requestor_email` (string): Email of the user who requested the exception
  - `requestor_name` (string): Name of the user who requested the exception
  - `reversion_scan_status` (string, enum: COMPLETED, FAILED, IN_PROGRESS, PENDING): Reversion scan status
  - `reversion_scan_ts` (string date-time): Timestamp of the last reversion scan
  - `rule` (string): JSON-encoded filter rule
  - `status` (string, enum: APPROVED, DISABLED, EXPIRED, NO_DECISION_MADE, PENDING_DECISION, REJECTED, SELF_APPROVED): Exception status

## Insert parsed alerts

> Upload alerts from external alert sources in Cortex XDR format. Cortex XDR displays alerts that are parsed successfully in related incidents and views.\
> \
> You can send 600 alerts per minute. Each request can contain a maximum of 60 alerts.\
> \
> Required license: \*\*Cortex XDR Pro per Endpoint\*\* or \*\*Cortex XDR Pro per GB\*\*

Server: `https://api-yourfqdn`

Authentication:
- `api_key` (type apiKey, in header, name Authorization)

Tag `Issues`

**POST** `/public_api/v1/alerts/insert_parsed_alerts/` (insertParsedAlerts)
Request body (application/json):
- `request_data` (object): The request payload containing the alerts to upload.
  - `alerts` (array of object): The external alerts you want to upload to Cortex XDR.
    - `action_status` (string): The action status of the alert (for example, `Reported`).
    - `alert_description` (string): A description of the alert.
    - `alert_name` (string): The name of the alert.
    - `event_timestamp` (integer): The Unix timestamp (in milliseconds) of when the event occurred.
    - `local_ip` (string): The local IPv4 address associated with the alert.
    - `local_ip_v6` (string): The local IPv6 address associated with the alert.
    - `local_port` (string): The local port associated with the alert.
    - `product` (string): The name of the product that generated the alert.
    - `remote_ip` (string): The remote IPv4 address associated with the alert.
    - `remote_ip_v6` (string): The remote IPv6 address associated with the alert.
    - `remote_port` (string): The remote port associated with the alert.
    - `severity` (string, enum: Low, Medium, High, Critical): The severity of the alert.
    - `vendor` (string): The name of the vendor that generated the alert.
Responses:
- 200: Successful response
  - (boolean): `true` indicates the upload was successful.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]
