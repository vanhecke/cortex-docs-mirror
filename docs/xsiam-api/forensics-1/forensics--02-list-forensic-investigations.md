# Forensics

Path: Cortex XSIAM APIs > Forensics
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/forensics-1/forensics
Part: 2 of 4
## List forensic investigations

> Returns all forensic investigations visible to the caller's scope.\
> \
> Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

```yaml
paths:
  "/public_api/v1/forensics/investigations":
    post:
      summary: List forensic investigations
      description: |-
        Returns all forensic investigations visible to the caller's scope.

        Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.
        RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.
      operationId: getForensicsInvestigations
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
                  description: Empty object. No request parameters are accepted.
                  additionalProperties: false
              required:
              - request_data
      responses:
        '200':
          description: List of investigations.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/InvestigationsResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '500':
          "$ref": "#/components/responses/InternalError"
components:
  schemas:
    InvestigationsResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            data:
              type: array
              items:
                "$ref": "#/components/schemas/Investigation"
            total_count:
              type: integer
    Investigation:
      type: object
      properties:
        id:
          type: string
          format: uuid
        created_at:
          type: string
          format: date-time
        updated_at:
          type: string
          format: date-time
        created_by:
          type: string
          description: Email or identifier of the user that created the investigation.
        updated_by:
          type: string
          description: Email or identifier of the user that last updated the investigation.
        name:
          type: string
        description:
          type: string
        status:
          type: string
          enum:
          - open
          - close_pending
        expires_at:
          type: string
          format: date-time
          nullable: true
        total_collections:
          type: integer
          nullable: true
        completed_collections:
          type: integer
          nullable: true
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

## List collections in an investigation

> Returns all hunt (scheduled/on-demand artifact searches across multiple endpoints) and triage (targeted artifact collections from specific endpoints) collections that belong to a specific investigation, grouped by type.\
> \
> Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

```yaml
paths:
  "/public_api/v1/forensics/investigations/collections":
    post:
      summary: List collections in an investigation
      description: |-
        Returns all hunt (scheduled/on-demand artifact searches across multiple endpoints) and triage (targeted artifact collections from specific endpoints) collections that belong to a specific investigation, grouped by type.

        Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.
        RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.
      operationId: getForensicsInvestigationCollections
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
                  properties:
                    investigation_id:
                      "$ref": "#/components/schemas/InvestigationId"
              required:
              - request_data
      responses:
        '200':
          description: Collections grouped by type.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/CollectionsResponse"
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
    CollectionsResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            data:
              "$ref": "#/components/schemas/CollectionsByType"
            total_count:
              type: integer
    CollectionsByType:
      type: object
      properties:
        hunts:
          type: array
          items:
            "$ref": "#/components/schemas/HuntCollection"
        triages:
          type: array
          items:
            "$ref": "#/components/schemas/TriageCollection"
    HuntCollection:
      type: object
      properties:
        id:
          type: string
          format: uuid
        type:
          type: string
          enum:
          - hunt
        investigation_id:
          type: string
          format: uuid
        name:
          type: string
        os:
          type: string
          description: Operating system the collection targets (for example `WINDOWS`, `LINUX`, `MACOS`).
        last_received_at:
          type: integer
          description: Epoch-millisecond timestamp of the most recent result received for the collection.
        status:
          type: string
          nullable: true
        total_searches:
          type: integer
        searches:
          type: array
          items:
            type: string
            format: uuid
          description: Identifiers of the hunt searches belonging to this collection.
    TriageCollection:
      type: object
      properties:
        id:
          type: string
          format: uuid
        type:
          type: string
          enum:
          - triage
        investigation_id:
          type: string
          format: uuid
        name:
          type: string
        os:
          type: string
        last_received_at:
          type: integer
          description: Epoch-millisecond timestamp of the most recent result received for the collection.
        status:
          type: string
          nullable: true
        total_agents:
          type: integer
        agents:
          type: array
          items:
            type: string
            format: uuid
          description: Identifiers of the agents that contributed data to this collection.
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

## List results of a hunt search

> Returns the summary results (one entry per artifact category, such as PERSISTENCE or EXECUTION, produced by the search) of a specific hunt search inside a hunt collection.\
> \
> Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.\
> RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.

```yaml
paths:
  "/public_api/v1/forensics/investigations/collections/hunt":
    post:
      summary: List results of a hunt search
      description: |-
        Returns the summary results (one entry per artifact category, such as PERSISTENCE or EXECUTION, produced by the search) of a specific hunt search inside a hunt collection.

        Required licenses: Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus with endpoints and the Forensics add-on.
        RBAC permission: Forensics > View, which is included in the following built-in roles: Viewer, Investigator, Privileged Investigator, and Administrator.
      operationId: getForensicsHuntResults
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
                  - search_id
                  properties:
                    investigation_id:
                      "$ref": "#/components/schemas/InvestigationId"
                    collection_id:
                      allOf:
                      - "$ref": "#/components/schemas/CollectionId"
                      description: Identifier of the hunt collection. Must reference a hunt-type collection that belongs to `investigation_id`.
                    search_id:
                      allOf:
                      - "$ref": "#/components/schemas/SearchId"
                      description: Identifier of the hunt search whose results should be returned. Must belong to `collection_id`.
              required:
              - request_data
      responses:
        '200':
          description: Hunt result rows.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/HuntResultsResponse"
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
    SearchId:
      type: string
      format: uuid
      description: UUID v4 identifier of a hunt search.
    HuntResultsResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            data:
              type: array
              items:
                "$ref": "#/components/schemas/HuntResult"
            total_count:
              type: integer
    HuntResult:
      type: object
      properties:
        id:
          type: string
          format: uuid
        created_at:
          type: string
          format: date-time
        category:
          type: string
          description: Logical category of the artifact returned by the search.
        artifact_type:
          type: string
          description: Public name of the forensic artifact table that holds the result rows. Use this value as `artifact_type` when calling `/get_data`.
        filters:
          type: object
          description: Search parameters that were applied to produce the result.
          additionalProperties: true
        status:
          type: string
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

