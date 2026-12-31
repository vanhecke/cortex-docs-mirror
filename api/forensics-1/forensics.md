# Forensics
Applies to: XSIAM CLOUD
Other versions: XSIAM XDR CLOUD `../forensics/forensics.md`
src: xsiam-api/forensics-1/forensics, cortex-cloud-api/forensics-1/forensics

Public API endpoints for browsing forensic investigations, their hunt and triage collections, and the artifact data collected for them.

## List forensic investigations

[only XSIAM]

> Returns all forensic investigations visible to the caller's scope.\
> \
> Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

[/only]

[only CLOUD]

> Returns all forensic investigations visible to the caller's scope.\
> \
> Required licenses: Cortex Cloud Runtime Security with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

[/only]

Server: `https://api-{{fqdn}}`

Tag `Forensics`

**POST** `/public_api/v1/forensics/investigations` (getForensicsInvestigations)
Request body (application/json, required):
- `request_data` (object, required): Empty object. No request parameters are accepted.
Responses:
- 200: List of investigations.
  - `InvestigationsResponse`
- 400: Invalid or missing parameters. Returned for example when a required id is missing or not a valid UUID v4, `artifact_type` is missing, pagination is out of range or the wrong type-specific id (`search_id` vs `agent_id`) is sent for the collection type.
  - `error` (string)
- 401: Unauthorized access.
  - `error` (string)
- 403: The caller does not have access to the requested investigation (out-of-scope).
  - `error` (string)
- 500: Internal server error.
  - `error` (string)

Schemas:
- `InvestigationsResponse` (object)
  - `reply` (object)
    - `data` (array of `Investigation`)
    - `total_count` (integer)
- `Investigation` (object)
  - `completed_collections` (integer)
  - `created_at` (string date-time)
  - `created_by` (string): Email or identifier of the user that created the investigation.
  - `description` (string)
  - `expires_at` (string date-time)
  - `id` (string uuid)
  - `name` (string)
  - `status` (string, enum: open, close_pending)
  - `total_collections` (integer)
  - `updated_at` (string date-time)
  - `updated_by` (string): Email or identifier of the user that last updated the investigation.

## List collections in an investigation

[only XSIAM]

> Returns all hunt (scheduled/on-demand artifact searches across multiple endpoints) and triage (targeted artifact collections from specific endpoints) collections that belong to a specific investigation, grouped by type.\
> \
> Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

[/only]

[only CLOUD]

> Returns all hunt (scheduled/on-demand artifact searches across multiple endpoints) and triage (targeted artifact collections from specific endpoints) collections that belong to a specific investigation, grouped by type.\
> \
> Required licenses: Cortex Cloud Runtime Security with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

[/only]

Server: `https://api-{{fqdn}}`

Tag `Forensics`

**POST** `/public_api/v1/forensics/investigations/collections` (getForensicsInvestigationCollections)
Request body (application/json, required):
- `request_data` (object, required)
  - `investigation_id` (`InvestigationId`, required)
Responses:
- 200: Collections grouped by type.
  - `CollectionsResponse`
- 400: Invalid or missing parameters. Returned for example when a required id is missing or not a valid UUID v4, `artifact_type` is missing, pagination is out of range or the wrong type-specific id (`search_id` vs `agent_id`) is sent for the collection type.
  - `error` (string)
- 401: Unauthorized access.
  - `error` (string)
- 403: The caller does not have access to the requested investigation (out-of-scope).
  - `error` (string)
- 404: The referenced entity does not exist, or the relationship is invalid (collection not in investigation, agent not in triage, search not in collection).
  - `error` (string)
- 500: Internal server error.
  - `error` (string)

Schemas:
- `InvestigationId` (string uuid): UUID v4 identifier of a forensic investigation.
  - (string uuid): UUID v4 identifier of a forensic investigation.
- `CollectionsResponse` (object)
  - `reply` (object)
    - `data` (`CollectionsByType`)
    - `total_count` (integer)
- `CollectionsByType` (object)
  - `hunts` (array of `HuntCollection`)
  - `triages` (array of `TriageCollection`)
- `HuntCollection` (object)
  - `id` (string uuid)
  - `investigation_id` (string uuid)
  - `last_received_at` (integer): Epoch-millisecond timestamp of the most recent result received for the collection.
  - `name` (string)
  - `os` (string): Operating system the collection targets (for example `WINDOWS`, `LINUX`, `MACOS`).
  - `searches` (array of string uuid): Identifiers of the hunt searches belonging to this collection.
  - `status` (string)
  - `total_searches` (integer)
  - `type` (string, enum: hunt)
- `TriageCollection` (object)
  - `agents` (array of string uuid): Identifiers of the agents that contributed data to this collection.
  - `id` (string uuid)
  - `investigation_id` (string uuid)
  - `last_received_at` (integer): Epoch-millisecond timestamp of the most recent result received for the collection.
  - `name` (string)
  - `os` (string)
  - `status` (string)
  - `total_agents` (integer)
  - `type` (string, enum: triage)

## List results of a hunt search

[only XSIAM]

> Returns the summary results (one entry per artifact category, such as PERSISTENCE or EXECUTION, produced by the search) of a specific hunt search inside a hunt collection.\
> \
> Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

[/only]

[only CLOUD]

> Returns the summary results (one entry per artifact category, such as PERSISTENCE or EXECUTION, produced by the search) of a specific hunt search inside a hunt collection.\
> \
> Required licenses: Cortex Cloud Runtime Security with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

[/only]

Server: `https://api-{{fqdn}}`

Tag `Forensics`

**POST** `/public_api/v1/forensics/investigations/collections/hunt` (getForensicsHuntResults)
Request body (application/json, required):
- `request_data` (object, required)
  - `collection_id` (required): Identifier of the hunt collection. Must reference a hunt-type collection that belongs to `investigation_id`.
    - allOf:
      - `CollectionId`
    - (): Identifier of the hunt collection. Must reference a hunt-type collection that belongs to `investigation_id`.
  - `investigation_id` (`InvestigationId`, required)
  - `search_id` (required): Identifier of the hunt search whose results should be returned. Must belong to `collection_id`.
    - allOf:
      - `SearchId`
    - (): Identifier of the hunt search whose results should be returned. Must belong to `collection_id`.
Responses:
- 200: Hunt result rows.
  - `HuntResultsResponse`
- 400: Invalid or missing parameters. Returned for example when a required id is missing or not a valid UUID v4, `artifact_type` is missing, pagination is out of range or the wrong type-specific id (`search_id` vs `agent_id`) is sent for the collection type.
  - `error` (string)
- 401: Unauthorized access.
  - `error` (string)
- 403: The caller does not have access to the requested investigation (out-of-scope).
  - `error` (string)
- 404: The referenced entity does not exist, or the relationship is invalid (collection not in investigation, agent not in triage, search not in collection).
  - `error` (string)
- 500: Internal server error.
  - `error` (string)

Schemas:
- `CollectionId` (string uuid): UUID v4 identifier of a hunt or triage collection.
  - (string uuid): UUID v4 identifier of a hunt or triage collection.
- `InvestigationId` (string uuid): UUID v4 identifier of a forensic investigation.
  - (string uuid): UUID v4 identifier of a forensic investigation.
- `SearchId` (string uuid): UUID v4 identifier of a hunt search.
  - (string uuid): UUID v4 identifier of a hunt search.
- `HuntResultsResponse` (object)
  - `reply` (object)
    - `data` (array of `HuntResult`)
    - `total_count` (integer)
- `HuntResult` (object)
  - `artifact_type` (string): Public name of the forensic artifact table that holds the result rows. Use this value as `artifact_type` when calling `/get_data`.
  - `category` (string): Logical category of the artifact returned by the search.
  - `created_at` (string date-time)
  - `filters` (object): Search parameters that were applied to produce the result.
  - `id` (string uuid)
  - `status` (string)
  - `total_results` (integer)

## List triage results for an agent

[only XSIAM]

> Returns the artifact summaries collected from a specific endpoint agent inside a triage collection, separated into structured data artifacts (e.g., AMCACHE, REGISTRY) and collected-file artifacts (e.g., MFT, EVTX).\
> \
> Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

[/only]

[only CLOUD]

> Returns the artifact summaries collected from a specific endpoint agent inside a triage collection, separated into structured data artifacts (e.g., AMCACHE, REGISTRY) and collected-file artifacts (e.g., MFT, EVTX).\
> \
> Required licenses: Cortex Cloud Runtime Security with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

[/only]

Server: `https://api-{{fqdn}}`

Tag `Forensics`

**POST** `/public_api/v1/forensics/investigations/collections/triage` (getForensicsTriageResults)
Request body (application/json, required):
- `request_data` (object, required)
  - `agent_id` (required): Identifier of the agent whose triage results should be returned. The agent must belong to `collection_id`.
    - allOf:
      - `AgentId`
    - (): Identifier of the agent whose triage results should be returned. The agent must belong to `collection_id`.
  - `collection_id` (required): Identifier of the triage collection. Must reference a triage-type collection that belongs to `investigation_id`.
    - allOf:
      - `CollectionId`
    - (): Identifier of the triage collection. Must reference a triage-type collection that belongs to `investigation_id`.
  - `investigation_id` (`InvestigationId`, required)
Responses:
- 200: Triage artifact summaries grouped by type.
  - `TriageResultsResponse`
- 400: Invalid or missing parameters. Returned for example when a required id is missing or not a valid UUID v4, `artifact_type` is missing, pagination is out of range or the wrong type-specific id (`search_id` vs `agent_id`) is sent for the collection type.
  - `error` (string)
- 401: Unauthorized access.
  - `error` (string)
- 403: The caller does not have access to the requested investigation (out-of-scope).
  - `error` (string)
- 404: The referenced entity does not exist, or the relationship is invalid (collection not in investigation, agent not in triage, search not in collection).
  - `error` (string)
- 500: Internal server error.
  - `error` (string)

Schemas:
- `AgentId` (string uuid): UUID v4 identifier of an endpoint agent.
  - (string uuid): UUID v4 identifier of an endpoint agent.
- `CollectionId` (string uuid): UUID v4 identifier of a hunt or triage collection.
  - (string uuid): UUID v4 identifier of a hunt or triage collection.
- `InvestigationId` (string uuid): UUID v4 identifier of a forensic investigation.
  - (string uuid): UUID v4 identifier of a forensic investigation.
- `TriageResultsResponse` (object)
  - `reply` (object)
    - `data` (`TriageResultsByType`)
    - `total_count` (integer)
- `TriageDataArtifactSummary` (object)
  - `artifact_type` (string)
  - `created_at` (integer): Epoch-millisecond timestamp.
  - `id` (string uuid)
  - `status` (string): Normalised upper-case status (for example `COMPLETED`, `FAILED`).
  - `total_results` (integer)
- `TriageFileArtifactSummary` (object)
  - `artifact_type` (string)
  - `created_at` (integer): Epoch-millisecond timestamp.
  - `failed_file_paths` (array of string): File paths that the agent failed to collect. Populated when the artifact did not succeed.
  - `id` (string uuid)
  - `status` (string)
  - `successful_file_paths` (array of string): File paths that were collected successfully. Populated only when the artifact succeeded.
  - `total_files` (integer)
  - `total_results` (integer)
- `TriageResultsByType` (object)
  - `data` (array of `TriageDataArtifactSummary`)
  - `files` (array of `TriageFileArtifactSummary`)

## Get artifact data rows from a collection

[only XSIAM]

> Returns the actual collected artifact rows (records) for a hunt search or a triage agent.\
> \
> Exactly one of \`search\_id\` or \`agent\_id\` must be provided, matching the type of \`collection\_id\`:\
> \
> \- For a \*\*hunt\*\* collection, send \`search\_id\`.\
> \- For a \*\*triage\*\* collection, send \`agent\_id\`.\
> \
> Sending the wrong identifier for the collection type returns \`400 Bad Request\`.\
> \
> The per-row schema depends on the requested \`artifact\_type\` (e.g., registry keys, process execution logs) and is not enumerated in this document.\
> \
> Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

[/only]

[only CLOUD]

> Returns the actual collected artifact rows (records) for a hunt search or a triage agent.\
> \
> Exactly one of \`search\_id\` or \`agent\_id\` must be provided, matching the type of \`collection\_id\`:\
> \
> \- For a \*\*hunt\*\* collection, send \`search\_id\`.\
> \- For a \*\*triage\*\* collection, send \`agent\_id\`.\
> \
> Sending the wrong identifier for the collection type returns \`400 Bad Request\`.\
> \
> The per-row schema depends on the requested \`artifact\_type\` (e.g., registry keys, process execution logs) and is not enumerated in this document.\
> \
> Required licenses: Cortex Cloud Runtime Security with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

[/only]

Server: `https://api-{{fqdn}}`

Tag `Forensics`

**POST** `/public_api/v1/forensics/investigations/collections/get_data` (getForensicsCollectionData)
Request body (application/json, required):
- `request_data` (object, required)
  - `agent_id` (): Required when `collection_id` is a triage collection. Must be omitted for hunt collections.
    - allOf:
      - `AgentId`
    - (): Required when `collection_id` is a triage collection. Must be omitted for hunt collections.
  - `artifact_type` (`ArtifactType`, required)
  - `collection_id` (`CollectionId`, required)
  - `investigation_id` (`InvestigationId`, required)
  - `search_from` (`SearchFrom`)
  - `search_id` (): Required when `collection_id` is a hunt collection. Must be omitted for triage collections.
    - allOf:
      - `SearchId`
    - (): Required when `collection_id` is a hunt collection. Must be omitted for triage collections.
  - `search_to` (`SearchTo`)
Responses:
- 200: Artifact rows. The shape of each item depends on `artifact_type`.
  - `RawRowsResponse`
- 400: Invalid or missing parameters. Returned for example when a required id is missing or not a valid UUID v4, `artifact_type` is missing, pagination is out of range or the wrong type-specific id (`search_id` vs `agent_id`) is sent for the collection type.
  - `error` (string)
- 401: Unauthorized access.
  - `error` (string)
- 403: The caller does not have access to the requested investigation (out-of-scope).
  - `error` (string)
- 404: The referenced entity does not exist, or the relationship is invalid (collection not in investigation, agent not in triage, search not in collection).
  - `error` (string)
- 500: Internal server error.
  - `error` (string)

Schemas:
- `AgentId` (string uuid): UUID v4 identifier of an endpoint agent.
  - (string uuid): UUID v4 identifier of an endpoint agent.
- `ArtifactType` (string, minLength 1): Name of the forensic artifact (table) to query. Must be a known artifact type registered in the forensic artifacts engine (for example `REGISTRY`, `AMCACHE`, `CHROME_HISTORY`, `MFT`, `EVTX`, `SHIMCACHE`).
  - (string, minLength 1): Name of the forensic artifact (table) to query. Must be a known artifact type registered in the forensic artifacts engine (for example `REGISTRY`, `AMCACHE`, `CHROME_HISTORY`, `MFT`, `EVTX`, `SHIMCACHE`).
- `CollectionId` (string uuid): UUID v4 identifier of a hunt or triage collection.
  - (string uuid): UUID v4 identifier of a hunt or triage collection.
- `InvestigationId` (string uuid): UUID v4 identifier of a forensic investigation.
  - (string uuid): UUID v4 identifier of a forensic investigation.
- `SearchFrom` (integer, minimum 0, default `0`): Zero-based start index for pagination.
  - (integer, minimum 0, default `0`): Zero-based start index for pagination.
- `SearchId` (string uuid): UUID v4 identifier of a hunt search.
  - (string uuid): UUID v4 identifier of a hunt search.
- `SearchTo` (integer, minimum 0): Exclusive end index for pagination. Defaults to `search_from + 1000`. The page window (`search_to - search_from`) must be `<= 1000` to prevent query timeouts and ensure optimal performance.
  - (integer, minimum 0): Exclusive end index for pagination. Defaults to `search_from + 1000`. The page window (`search_to - search_from`) must be `<= 1000` to prevent query timeouts and ensure optimal performance.
- `RawRowsResponse` (object)
  - `reply` (object)
    - `data` (array of object) Items: Artifact row whose shape depends on `artifact_type`.
    - `total_count` (integer)

## Get host timeline rows for an agent

[only XSIAM]

> Returns the chronological host-timeline events (such as process creation, file modifications, and network connections) collected from a specific endpoint agent inside a triage collection. Supports pagination.\
> \
> Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

[/only]

[only CLOUD]

> Returns the chronological host-timeline events (such as process creation, file modifications, and network connections) collected from a specific endpoint agent inside a triage collection. Supports pagination.\
> \
> Required licenses: Cortex Cloud Runtime Security with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

[/only]

Server: `https://api-{{fqdn}}`

Tag `Forensics`

**POST** `/public_api/v1/forensics/investigations/collections/triage/host_timeline` (getForensicsHostTimeline)
Request body (application/json, required):
- `request_data` (object, required)
  - `agent_id` (`AgentId`, required)
  - `collection_id` (required): Identifier of the triage collection.
    - allOf:
      - `CollectionId`
    - (): Identifier of the triage collection.
  - `investigation_id` (`InvestigationId`, required)
  - `search_from` (`SearchFrom`)
  - `search_to` (`SearchTo`)
Responses:
- 200: Host-timeline rows.
  - `HostTimelineResponse`
- 400: Invalid or missing parameters. Returned for example when a required id is missing or not a valid UUID v4, `artifact_type` is missing, pagination is out of range or the wrong type-specific id (`search_id` vs `agent_id`) is sent for the collection type.
  - `error` (string)
- 401: Unauthorized access.
  - `error` (string)
- 403: The caller does not have access to the requested investigation (out-of-scope).
  - `error` (string)
- 404: The referenced entity does not exist, or the relationship is invalid (collection not in investigation, agent not in triage, search not in collection).
  - `error` (string)
- 500: Internal server error.
  - `error` (string)

Schemas:
- `AgentId` (string uuid): UUID v4 identifier of an endpoint agent.
  - (string uuid): UUID v4 identifier of an endpoint agent.
- `CollectionId` (string uuid): UUID v4 identifier of a hunt or triage collection.
  - (string uuid): UUID v4 identifier of a hunt or triage collection.
- `InvestigationId` (string uuid): UUID v4 identifier of a forensic investigation.
  - (string uuid): UUID v4 identifier of a forensic investigation.
- `SearchFrom` (integer, minimum 0, default `0`): Zero-based start index for pagination.
  - (integer, minimum 0, default `0`): Zero-based start index for pagination.
- `SearchTo` (integer, minimum 0): Exclusive end index for pagination. Defaults to `search_from + 1000`. The page window (`search_to - search_from`) must be `<= 1000` to prevent query timeouts and ensure optimal performance.
  - (integer, minimum 0): Exclusive end index for pagination. Defaults to `search_from + 1000`. The page window (`search_to - search_from`) must be `<= 1000` to prevent query timeouts and ensure optimal performance.
- `HostTimelineResponse` (object)
  - `reply` (object)
    - `data` (array of `HostTimelineRow`)
    - `total_count` (integer)
- `HostTimelineRow` (object)
  - `agent_id` (string uuid)
  - `data` (object): Event-type-specific payload.
  - `description` (string)
  - `generated_time` (integer): Epoch-millisecond timestamp at which the row was generated by the agent.
  - `host_name` (string)
  - `os` (string)
  - `source_row_uuid` (string uuid)
  - `tags` (array of string)
  - `timeline_id` (string)
  - `timestamp` (integer): Epoch-millisecond timestamp of the event itself.
  - `timestamp_partition` (integer): Date partition (YYYYMMDD) the row belongs to.
  - `type` (string): Event type (for example `PROCESS`, `FILE`, `REGISTRY`).
  - `user` (string)
  - `uuid` (string uuid)

## List files collected by a triage artifact

[only XSIAM]

> Returns the individual files collected for a given file-producing artifact type (such as raw event logs or system files) from a specific endpoint agent inside a triage collection. Each item references a single collected file path; \`download\_url\` is populated with a secure, time-limited signed URL only when the file is available for download.\
> \
> Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

[/only]

[only CLOUD]

> Returns the individual files collected for a given file-producing artifact type (such as raw event logs or system files) from a specific endpoint agent inside a triage collection. Each item references a single collected file path; \`download\_url\` is populated with a secure, time-limited signed URL only when the file is available for download.\
> \
> Required licenses: Cortex Cloud Runtime Security with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

[/only]

Server: `https://api-{{fqdn}}`

Tag `Forensics`

**POST** `/public_api/v1/forensics/investigations/collections/triage/get_files` (getForensicsTriageFiles)
Request body (application/json, required):
- `request_data` (object, required)
  - `agent_id` (`AgentId`, required)
  - `artifact_type` (required): Name of the file-collecting artifact (for example `MFT`).
    - allOf:
      - `ArtifactType`
    - (): Name of the file-collecting artifact (for example `MFT`).
  - `collection_id` (required): Identifier of the triage collection.
    - allOf:
      - `CollectionId`
    - (): Identifier of the triage collection.
  - `investigation_id` (`InvestigationId`, required)
Responses:
- 200: Collected files for the requested artifact.
  - `TriageFilesResponse`
- 400: Invalid or missing parameters. Returned for example when a required id is missing or not a valid UUID v4, `artifact_type` is missing, pagination is out of range or the wrong type-specific id (`search_id` vs `agent_id`) is sent for the collection type.
  - `error` (string)
- 401: Unauthorized access.
  - `error` (string)
- 403: The caller does not have access to the requested investigation (out-of-scope).
  - `error` (string)
- 404: The referenced entity does not exist, or the relationship is invalid (collection not in investigation, agent not in triage, search not in collection).
  - `error` (string)
- 500: Internal server error.
  - `error` (string)

Schemas:
- `AgentId` (string uuid): UUID v4 identifier of an endpoint agent.
  - (string uuid): UUID v4 identifier of an endpoint agent.
- `ArtifactType` (string, minLength 1): Name of the forensic artifact (table) to query. Must be a known artifact type registered in the forensic artifacts engine (for example `REGISTRY`, `AMCACHE`, `CHROME_HISTORY`, `MFT`, `EVTX`, `SHIMCACHE`).
  - (string, minLength 1): Name of the forensic artifact (table) to query. Must be a known artifact type registered in the forensic artifacts engine (for example `REGISTRY`, `AMCACHE`, `CHROME_HISTORY`, `MFT`, `EVTX`, `SHIMCACHE`).
- `CollectionId` (string uuid): UUID v4 identifier of a hunt or triage collection.
  - (string uuid): UUID v4 identifier of a hunt or triage collection.
- `InvestigationId` (string uuid): UUID v4 identifier of a forensic investigation.
  - (string uuid): UUID v4 identifier of a forensic investigation.
- `TriageFilesResponse` (object)
  - `reply` (object)
    - `data` (array of `TriageCollectedFile`)
    - `total_count` (integer)
- `TriageCollectedFile` (object)
  - `available_for_download` (boolean)
  - `download_url` (string uri): Time-limited signed URL to download the file. Populated only when `available_for_download` is `true`.
  - `file_path` (string)
  - `id` (string uuid): Identifier of the parent triage-result row.
  - `time_collected` (integer): Epoch-millisecond timestamp at which the file was collected.
