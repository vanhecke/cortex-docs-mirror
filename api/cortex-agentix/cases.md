# Cases
Applies to: AGENTIX
Other versions: XSIAM XDR CLOUD `../cases-apis/cases.md`
src: agentix-api/cortex-agentix/cases

APIs for managing cases

## Retrieve Cases based on filters

> This endpoint retrieves a list of cases that match the specified filter criteria. It supports filtering by \`case\_id\`, \`case\_domain\`, \`status\_progress\`, \`severity\`, and \`creation\_time\`, along with sorting and pagination.\
> \
> Request Body:\
> \- \`request\_data\`: Object containing filter criteria\
>   \- \`filters\`: Array of filter objects\
>     \- \`field\`: String (enum: 'case\_id', 'case\_domain', 'severity', 'creation\_time', 'status\_progress')\
>     \- \`operator\`: String (enum: 'in', 'gte', 'lte')\
>     \- \`value\`: Array of integers/strings or single integer\
> \- \`search\_from\`: Integer (default: 0) - Starting index for pagination\
> \- \`search\_to\`: Integer (default: 100) - Ending index for pagination\
> \- \`sort\`: Object for sorting results\
>   \- \`field\`: String (enum: 'creation\_time', 'severity', 'case\_id')\
>   \- \`keyword\`: String (enum: 'asc', 'desc') - Sort order

Server: `https://api-{{fqdn}}`

Tag `Cases`

**POST** `/public_api/v1/case/search` (getCases)
This endpoint retrieves a list of cases that match the specified filter criteria. It supports filtering by `case_id`, `case_domain`, `status_progress`, `severity`, and `creation_time`, along with sorting and pagination. Request Body: - `request_data`: Object containing filter criteria - `filters`: Array of filter objects - `field`: String (enum: 'case_id', 'case_domain', 'severity', 'creation_time', 'status_progress') - `operator`: String (enum: 'in', 'gte', 'lte') - `value`: Array of integers/strings or single integer - `search_from`: Integer (default: 0) - Starting index for pagination - `search_to`: Integer (default: 100) - Ending index for pagination - `sort`: Object for sorting results - `field`: String (enum: 'creation_time', 'severity', 'case_id') - `keyword`: String (enum: 'asc', 'desc') - Sort order
Request body (application/json, required):
- `request_data` (object)
  - `filters` (array of object)
    - `field` (string, enum: case_id, case_domain, severity, creation_time, status_progress): Specifies the field to filter cases by.
    - `operator` (string, enum: in, gte, lte): Comparison operator to use with the filter.
    - `value` (): Value(s) for filtering the cases.
      - oneOf:
        - (array of integer)
        - (array of string)
        - (integer)
      - (): Value(s) for filtering the cases.
  - `search_from` (integer, default `0`): Starting index for pagination.
  - `search_to` (integer, default `100`): Ending index for pagination.
  - `sort` (object)
    - `field` (string, enum: case_id, severity, creation_time)
    - `keyword` (string, enum: asc, desc): Sort order (ascending or descending).
Responses:
- 200: Successful response with cases
  - `reply` (object)
    - `DATA` (array of `Case`)
    - `FILTER_COUNT` (integer)
    - `TOTAL_COUNT` (integer)
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `Case` (object)
  - `artifacts` (array of string) Items: Unique identifier for the artifact
  - `assets` (array of string) Items: Unique identifier for the asset
  - `assigned_to` (string): ID of the assigned user
  - `assigned_to_name` (string): Name of the assigned user
  - `auto_resolve_case` (boolean): Indicates if the case is auto-resolved
  - `case_domain` (string): Domain associated with the case
  - `case_id` (string): Unique identifier for the case
  - `creation_time` (string date-time): Timestamp of case creation
  - `custom_fields` (object): Custom fields for additional metadata
  - `description` (string): Detailed description of the case
  - `is_automated` (boolean): Indicates if the case is automated
  - `is_cloud` (boolean): Indicates if the case is cloud-based
  - `issues` (array of string) Items: Unique identifier for the issue
  - `last_modified` (integer int64): Timestamp of last modification
  - `owner` (string): Owner of the case
  - `resolve_comment` (string)
  - `resolve_reason` (string, enum: RESOLVED_KNOWN_ISSUE, RESOLVED_DUPLICATE, RESOLVED_FALSE_POSITIVE, RESOLVED_OTHER, RESOLVED_TRUE_POSITIVE, RESOLVED_SECURITY_TESTING, RESOLVED_FIXED, RESOLVED_DISMISSED)
  - `score` (integer int32): Score assigned to the case
  - `scoring_type` (string): Scoring type applied to the case
  - `severity` (string, enum: INFO, LOW, MEDIUM, HIGH, CRITICAL)
  - `status_progress` (string, enum: NEW, UNDER_INVESTIGATION, RESOLVED)

## Update existing case

> Update an existing case in the system. \*\*Users can only update one case at a time.\*\*  \
> \- At least one of the following fields is \*\*mandatory\*\*:  \
>   \- case\_id

Server: `https://api-{{fqdn}}`

Tag `Cases`

**POST** `/public_api/v1/case/update/{case-id}` (updateCase)
Update an existing case in the system. **Users can only update one case at a time.** - At least one of the following fields is **mandatory**: - case_id
Path parameters: `case-id` (integer, required): Numeric ID of the case to update
Request body (application/json, required):
- `request_data` (object)
  - `update_data` (`UpdateCase`)
Responses:
- 204: Case updated successfully
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `UpdateCase` (object)
  - `resolve_comment` (string)
  - `resolve_reason` (string, enum: RESOLVED_KNOWN_ISSUE, RESOLVED_DUPLICATE, RESOLVED_FALSE_POSITIVE, RESOLVED_OTHER, RESOLVED_TRUE_POSITIVE, RESOLVED_SECURITY_TESTING, RESOLVED_FIXED, RESOLVED_DISMISSED)
  - `status_progress` (string, required, enum: NEW, UNDER_INVESTIGATION, RESOLVED)

## Retrieve Case Artifacts by Case ID

> This endpoint retrieves the artifacts for a given case\_id

Server: `https://api-{{fqdn}}`

Tag `Cases`

**GET** `/public_api/v1/case/artifacts/{case-id}` (getCaseArtifacts)
Path parameters: `case-id` (integer, required): Numeric ID of the case
Responses:
- 200: Successful response with cases
  - `reply` (object)
    - `DATA` (array of `CaseArtifact`)
    - `FILTER_COUNT` (integer)
    - `TOTAL_COUNT` (integer)
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `CaseArtifact` (object)
  - `case_id` (integer): Case ID for which the artifacts are fetched
  - `file_artifacts` (object)
    - `DATA` (array of `Artifact`)
    - `TOTAL_COUNT` (integer)
  - `network_artifacts` (object)
    - `DATA` (array of `Artifact`)
    - `TOTAL_COUNT` (integer)
- `Artifact` (object)
  - `artifact_id` (string): Unique identifier for the artifact
  - `file_name` (string): File name for the artifact
  - `file_sha256` (string): File sha256 for the artifact
  - `file_signature_status` (string): File signature for the artifact
  - `file_wildfire_verdict` (string): File wildfire verdict for the artifact
  - `is_malicous` (boolean): Indicates if the artifact is malicous
  - `is_manual` (boolean): Indicates if the artifact is manual
  - `is_process` (boolean): Indicates if the artifact is related_to_process
  - `low_confidence` (boolean): Indicates the artifact confidence
  - `type` (string): Type of the artifact

## Get War Room entries

> Get the War Room entries for a specific case or alert. You can filter by timestamp, ID, and tags. You can also choose which type of entries you want to retrieve (notes, chat, attachments...).\
> The response depends on what type of entry you choose to retrieve.\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

Server: `https://api-yourfqdn`

Tag `Cases`

**POST** `/public_api/v1/entries/get` (post-public_api-v1-entries-get)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `filter` (object)
  - `categories` (array of string, items enum: tags, chats, notes, attachments, incidentInfo, commandAndResults, playbookTaskResult, playbookTaskStartAndDone, playbookErrors): The categories you want to filter and the results you want to receive: - `tags`: Tags added to the investigation. - `chats`: Communication between team members in the form of chat messages. - `notes`: Any entries marked as notes. - `attachments`: Any files uploaded to the War Room in a playbook, script, or by the analyst. - `incidentInfo`: The case history. - `commandAndResults`: Command and return the result of the command. - `playbookTaskResult`: Return the task result. - `playbookTaskStartAndDone`: Task and return the task result. - `playbookErrors`: When there are no playbook errors, the response returned is `0`.
  - `firstID` (string): Return results starting from the investigation ID in `firstID` until the last investigation ID.
  - `fromTime` (string): RFC3339 timestamp. Filter results from the time the entry is created until the latest entry.
  - `lastID` (string): Return results starting from the first investigation ID until the investigation ID in `lastID`.
  - `pagesize` (integer): Filter the results by the number of entries you want returned. `"pagesize": 0` returns all the results.
  - `tags` (array of string): If using the filter category of `tags`, include the tags you want to filter by.
- `id` (string): The ID of the case or alert you want to get the War Room entries of. For a case ID, prepend "CASE-" to the case ID. For example, if the case ID is 3, the value of `id` should be `CASE-3`. For alert IDs, just put the ID. For example, if the alert ID is 3, the value of `id` should be `3`.
Responses:
- 200: OK
  - `data` (array of object)
    - `category` (string)
    - `contents` (string)
    - `created` (string)
    - `format` (string)
    - `id` (string)
    - `investigationId` (string)
    - `isTodo` (boolean)
    - `modified` (string)
    - `parentContent` (string)
    - `tags` (array of string)
    - `user` (string)
  - `total` (integer)
- 400: Bad Request
  - `reply`
- 401: Unauthorized
  - `reply`
- 402: Payment Required
  - `reply`
- 403: Forbidden
  - `reply`
- 500: Internal Server Error
  - `reply`

[shared B0008]

## Add War Room entries

> Add an entry to the cases or alert War Room, including data.\
> Note: This endpoint only adds entries to existing War Rooms; it does not create them. Ensure that the War Room already exists before making this request.\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

Server: `https://api-yourfqdn`

Tag `Cases`

**POST** `/public_api/v1/entries/insert` (post-public_api-v1-entries-insert)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `data` (string): The data you want to add or the command you want to run in the War Room.
- `id` (string): The ID of the case or issue for which you want to add a War Room entry. For a case ID, prepend "CASE-" to the case ID. For example, if the case ID is 3, the value of `id` should be `CASE-3`. For alert IDs, just put the ID. For example, if the alert ID is 3, the value of `id` should be `3`.
Responses:
- 200: OK
  - `IndicatorTimeline` ()
  - `InstanceID` (string)
  - `Relationships` ()
  - `brand` (string)
  - `cacheVersn` (integer)
  - `category` (string)
  - `contents` (string)
  - `contentsSize` (integer)
  - `created` (string)
  - `cronView` (boolean)
  - `endingDate` (string)
  - `entryTask` ()
  - `errorSource` (string)
  - `file` (string)
  - `fileID` (string)
  - `fileMetadata` ()
  - `format` (string)
  - `id` (string)
  - `incidentCreationTime` (string)
  - `investigationCreationTime` (string)
  - `investigationId` (string)
  - `isTodo` (boolean)
  - `mirrored` (boolean)
  - `modified` (string)
  - `note` (boolean)
  - `parentContent` ()
  - `parentEntryTruncated` (boolean)
  - `parentId` (string)
  - `pinned` (boolean)
  - `playbookId` (string)
  - `recurrent` (boolean)
  - `reputationSize` (integer)
  - `reputations` ()
  - `retryTime` (string)
  - `scheduled` (boolean)
  - `scheduledEntryGuid` (string)
  - `sizeInBytes` (integer)
  - `startDate` (string)
  - `system` (string)
  - `tags` ()
  - `tagsRaw` ()
  - `taskId` (string)
  - `times` (integer)
  - `timezoneOffset` (integer)
  - `type` (integer)
  - `user` (string)
  - `version` (integer)
- 400: Bad Request
  - `reply`
- 401: Unauthorized
  - `reply`
- 402: Payment Required
  - `reply`
- 403: Forbidden
  - `reply`
- 500: Internal Server Error
  - `reply`

[shared B0008]
