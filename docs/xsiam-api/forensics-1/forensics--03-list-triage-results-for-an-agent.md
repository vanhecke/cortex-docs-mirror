# Forensics

Path: Cortex XSIAM APIs > Forensics
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/forensics-1/forensics
Part: 3 of 4
## List triage results for an agent

> Returns the artifact summaries collected from a specific endpoint agent inside a triage collection, separated into structured data artifacts (e.g., AMCACHE, REGISTRY) and collected-file artifacts (e.g., MFT, EVTX).\
> \
> Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

```yaml
paths:
  "/public_api/v1/forensics/investigations/collections/triage":
    post:
      summary: List triage results for an agent
      description: |-
        Returns the artifact summaries collected from a specific endpoint agent inside a triage collection, separated into structured data artifacts (e.g., AMCACHE, REGISTRY) and collected-file artifacts (e.g., MFT, EVTX).

        Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.
        RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.
      operationId: getForensicsTriageResults
      tags:
      - Forensics
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  required:
                  - investigation_id
                  - collection_id
                  - agent_id
                  properties:
                    investigation_id:
                      "$ref": "#/components/schemas/InvestigationId"
                    collection_id:
                      allOf:
                      - "$ref": "#/components/schemas/CollectionId"
                      description: Identifier of the triage collection. Must reference a triage-type collection that belongs to `investigation_id`.
                    agent_id:
                      allOf:
                      - "$ref": "#/components/schemas/AgentId"
                      description: Identifier of the agent whose triage results should be returned. The agent must belong to `collection_id`.
              required:
              - request_data
      responses:
        '200':
          description: Triage artifact summaries grouped by type.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/TriageResultsResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '404':
          "$ref": "#/components/responses/NotFound"
        '500':
          "$ref": "#/components/responses/InternalError"
components:
  schemas:
    InvestigationId:
      type: string
      format: uuid
      description: UUID v4 identifier of a forensic investigation.
    CollectionId:
      type: string
      format: uuid
      description: UUID v4 identifier of a hunt or triage collection.
    AgentId:
      type: string
      format: uuid
      description: UUID v4 identifier of an endpoint agent.
    TriageResultsResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            data:
              "$ref": "#/components/schemas/TriageResultsByType"
            total_count:
              type: integer
    TriageResultsByType:
      type: object
      properties:
        data:
          type: array
          items:
            "$ref": "#/components/schemas/TriageDataArtifactSummary"
        files:
          type: array
          items:
            "$ref": "#/components/schemas/TriageFileArtifactSummary"
    TriageDataArtifactSummary:
      type: object
      properties:
        id:
          type: string
          format: uuid
        created_at:
          type: integer
          description: Epoch-millisecond timestamp.
        artifact_type:
          type: string
        status:
          type: string
          description: Normalised upper-case status (for example `COMPLETED`, `FAILED`).
        total_results:
          type: integer
    TriageFileArtifactSummary:
      type: object
      properties:
        id:
          type: string
          format: uuid
        created_at:
          type: integer
          description: Epoch-millisecond timestamp.
        artifact_type:
          type: string
        status:
          type: string
        successful_file_paths:
          type: array
          items:
            type: string
          description: File paths that were collected successfully. Populated only when the artifact succeeded.
        failed_file_paths:
          type: array
          items:
            type: string
          description: File paths that the agent failed to collect. Populated when the artifact did not succeed.
        total_files:
          type: integer
        total_results:
          type: integer
  responses:
    BadRequest:
      description: Invalid or missing parameters. Returned for example when a required id is missing or not a valid UUID v4, `artifact_type` is missing, pagination is out of range or the wrong type-specific id (`search_id` vs `agent_id`) is sent for the collection type.
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    Unauthorized:
      description: Unauthorized access.
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    Forbidden:
      description: The caller does not have access to the requested investigation (out-of-scope).
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    NotFound:
      description: The referenced entity does not exist, or the relationship is invalid (collection not in investigation, agent not in triage, search not in collection).
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    InternalError:
      description: Internal server error.
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
```

## Get artifact data rows from a collection

> Returns the actual collected artifact rows (records) for a hunt search or a triage agent.\
> \
> Exactly one of `search_id` or `agent_id` must be provided, matching the type of `collection_id`:\
> \
> - For a **hunt** collection, send `search_id`.\
> - For a **triage** collection, send `agent_id`.\
> \
> Sending the wrong identifier for the collection type returns `400 Bad Request`.\
> \
> The per-row schema depends on the requested `artifact_type` (e.g., registry keys, process execution logs) and is not enumerated in this document.\
> \
> Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

```yaml
paths:
  "/public_api/v1/forensics/investigations/collections/get_data":
    post:
      summary: Get artifact data rows from a collection
      description: |-
        Returns the actual collected artifact rows (records) for a hunt search or a triage agent.

        Exactly one of `search_id` or `agent_id` must be provided, matching the type of `collection_id`:

        - For a **hunt** collection, send `search_id`.
        - For a **triage** collection, send `agent_id`.

        Sending the wrong identifier for the collection type returns `400 Bad Request`.

        The per-row schema depends on the requested `artifact_type` (e.g., registry keys, process execution logs) and is not enumerated in this document.

        Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.
        RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.
      operationId: getForensicsCollectionData
      tags:
      - Forensics
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  required:
                  - investigation_id
                  - collection_id
                  - artifact_type
                  properties:
                    investigation_id:
                      "$ref": "#/components/schemas/InvestigationId"
                    collection_id:
                      "$ref": "#/components/schemas/CollectionId"
                    artifact_type:
                      "$ref": "#/components/schemas/ArtifactType"
                    search_id:
                      allOf:
                      - "$ref": "#/components/schemas/SearchId"
                      description: Required when `collection_id` is a hunt collection. Must be omitted for triage collections.
                    agent_id:
                      allOf:
                      - "$ref": "#/components/schemas/AgentId"
                      description: Required when `collection_id` is a triage collection. Must be omitted for hunt collections.
                    search_from:
                      "$ref": "#/components/schemas/SearchFrom"
                    search_to:
                      "$ref": "#/components/schemas/SearchTo"
              required:
              - request_data
      responses:
        '200':
          description: Artifact rows. The shape of each item depends on `artifact_type`.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/RawRowsResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '404':
          "$ref": "#/components/responses/NotFound"
        '500':
          "$ref": "#/components/responses/InternalError"
components:
  schemas:
    InvestigationId:
      type: string
      format: uuid
      description: UUID v4 identifier of a forensic investigation.
    CollectionId:
      type: string
      format: uuid
      description: UUID v4 identifier of a hunt or triage collection.
    ArtifactType:
      type: string
      minLength: 1
      description: Name of the forensic artifact (table) to query. Must be a known artifact type registered in the forensic artifacts engine (for example `REGISTRY`, `AMCACHE`, `CHROME_HISTORY`, `MFT`, `EVTX`, `SHIMCACHE`).
    SearchId:
      type: string
      format: uuid
      description: UUID v4 identifier of a hunt search.
    AgentId:
      type: string
      format: uuid
      description: UUID v4 identifier of an endpoint agent.
    SearchFrom:
      type: integer
      minimum: 0
      default: 0
      description: Zero-based start index for pagination.
    SearchTo:
      type: integer
      minimum: 0
      description: Exclusive end index for pagination. Defaults to `search_from + 1000`. The page window (`search_to - search_from`) must be `<= 1000` to prevent query timeouts and ensure optimal performance.
    RawRowsResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            data:
              type: array
              items:
                type: object
                additionalProperties: true
                description: Artifact row whose shape depends on `artifact_type`.
            total_count:
              type: integer
  responses:
    BadRequest:
      description: Invalid or missing parameters. Returned for example when a required id is missing or not a valid UUID v4, `artifact_type` is missing, pagination is out of range or the wrong type-specific id (`search_id` vs `agent_id`) is sent for the collection type.
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    Unauthorized:
      description: Unauthorized access.
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    Forbidden:
      description: The caller does not have access to the requested investigation (out-of-scope).
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    NotFound:
      description: The referenced entity does not exist, or the relationship is invalid (collection not in investigation, agent not in triage, search not in collection).
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    InternalError:
      description: Internal server error.
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
```

