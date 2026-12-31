# Models
Applies to: XSIAM XDR CLOUD
src: xsiam-api/forensics/models, xdr-api/forensics/models, cortex-cloud-api/forensics/models

## The InvestigationId object

Schemas:
- `InvestigationId` (string uuid): UUID v4 identifier of a forensic investigation.
  - (string uuid): UUID v4 identifier of a forensic investigation.

## The CollectionId object

Schemas:
- `CollectionId` (string uuid): UUID v4 identifier of a hunt or triage collection.
  - (string uuid): UUID v4 identifier of a hunt or triage collection.

## The AgentId object

Schemas:
- `AgentId` (string uuid): UUID v4 identifier of an endpoint agent.
  - (string uuid): UUID v4 identifier of an endpoint agent.

## The SearchId object

Schemas:
- `SearchId` (string uuid): UUID v4 identifier of a hunt search.
  - (string uuid): UUID v4 identifier of a hunt search.

## The ArtifactType object

Schemas:
- `ArtifactType` (string, minLength 1): Name of the forensic artifact (table) to query. Must be a known artifact type registered in the forensic artifacts engine (for example `REGISTRY`, `AMCACHE`, `CHROME_HISTORY`, `MFT`, `EVTX`, `SHIMCACHE`).
  - (string, minLength 1): Name of the forensic artifact (table) to query. Must be a known artifact type registered in the forensic artifacts engine (for example `REGISTRY`, `AMCACHE`, `CHROME_HISTORY`, `MFT`, `EVTX`, `SHIMCACHE`).

## The SearchFrom object

Schemas:
- `SearchFrom` (integer, minimum 0, default `0`): Zero-based start index for pagination.
  - (integer, minimum 0, default `0`): Zero-based start index for pagination.

## The SearchTo object

Schemas:
- `SearchTo` (integer, minimum 0): Exclusive end index for pagination. Defaults to `search_from + 1000`. The page window (`search_to - search_from`) must be `<= 1000` to prevent query timeouts and ensure optimal performance.
  - (integer, minimum 0): Exclusive end index for pagination. Defaults to `search_from + 1000`. The page window (`search_to - search_from`) must be `<= 1000` to prevent query timeouts and ensure optimal performance.

## The Investigation object

Schemas:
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

## The HuntCollection object

Schemas:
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

## The TriageCollection object

Schemas:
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

## The CollectionsByType object

Schemas:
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

## The HuntResult object

Schemas:
- `HuntResult` (object)
  - `artifact_type` (string): Public name of the forensic artifact table that holds the result rows. Use this value as `artifact_type` when calling `/get_data`.
  - `category` (string): Logical category of the artifact returned by the search.
  - `created_at` (string date-time)
  - `filters` (object): Search parameters that were applied to produce the result.
  - `id` (string uuid)
  - `status` (string)
  - `total_results` (integer)

## The TriageDataArtifactSummary object

Schemas:
- `TriageDataArtifactSummary` (object)
  - `artifact_type` (string)
  - `created_at` (integer): Epoch-millisecond timestamp.
  - `id` (string uuid)
  - `status` (string): Normalised upper-case status (for example `COMPLETED`, `FAILED`).
  - `total_results` (integer)

## The TriageFileArtifactSummary object

Schemas:
- `TriageFileArtifactSummary` (object)
  - `artifact_type` (string)
  - `created_at` (integer): Epoch-millisecond timestamp.
  - `failed_file_paths` (array of string): File paths that the agent failed to collect. Populated when the artifact did not succeed.
  - `id` (string uuid)
  - `status` (string)
  - `successful_file_paths` (array of string): File paths that were collected successfully. Populated only when the artifact succeeded.
  - `total_files` (integer)
  - `total_results` (integer)

## The TriageResultsByType object

Schemas:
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

## The HostTimelineRow object

Schemas:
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

## The TriageCollectedFile object

Schemas:
- `TriageCollectedFile` (object)
  - `available_for_download` (boolean)
  - `download_url` (string uri): Time-limited signed URL to download the file. Populated only when `available_for_download` is `true`.
  - `file_path` (string)
  - `id` (string uuid): Identifier of the parent triage-result row.
  - `time_collected` (integer): Epoch-millisecond timestamp at which the file was collected.

## The InvestigationsResponse object

Schemas:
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
- `InvestigationsResponse` (object)
  - `reply` (object)
    - `data` (array of `Investigation`)
    - `total_count` (integer)

## The CollectionsResponse object

Schemas:
- `CollectionsByType` (object)
  - `hunts` (array of `HuntCollection`)
  - `triages` (array of `TriageCollection`)
- `CollectionsResponse` (object)
  - `reply` (object)
    - `data` (`CollectionsByType`)
    - `total_count` (integer)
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

## The HuntResultsResponse object

Schemas:
- `HuntResult` (object)
  - `artifact_type` (string): Public name of the forensic artifact table that holds the result rows. Use this value as `artifact_type` when calling `/get_data`.
  - `category` (string): Logical category of the artifact returned by the search.
  - `created_at` (string date-time)
  - `filters` (object): Search parameters that were applied to produce the result.
  - `id` (string uuid)
  - `status` (string)
  - `total_results` (integer)
- `HuntResultsResponse` (object)
  - `reply` (object)
    - `data` (array of `HuntResult`)
    - `total_count` (integer)

## The TriageResultsResponse object

Schemas:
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
- `TriageResultsResponse` (object)
  - `reply` (object)
    - `data` (`TriageResultsByType`)
    - `total_count` (integer)

## The RawRowsResponse object

Schemas:
- `RawRowsResponse` (object)
  - `reply` (object)
    - `data` (array of object) Items: Artifact row whose shape depends on `artifact_type`.
    - `total_count` (integer)

## The HostTimelineResponse object

Schemas:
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

## The TriageFilesResponse object

Schemas:
- `TriageCollectedFile` (object)
  - `available_for_download` (boolean)
  - `download_url` (string uri): Time-limited signed URL to download the file. Populated only when `available_for_download` is `true`.
  - `file_path` (string)
  - `id` (string uuid): Identifier of the parent triage-result row.
  - `time_collected` (integer): Epoch-millisecond timestamp at which the file was collected.
- `TriageFilesResponse` (object)
  - `reply` (object)
    - `data` (array of `TriageCollectedFile`)
    - `total_count` (integer)
