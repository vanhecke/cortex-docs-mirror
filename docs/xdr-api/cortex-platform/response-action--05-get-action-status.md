# Response Action

Path: Cortex XDR 6.x APIs > Cortex Platform > Response Action
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/cortex-platform/response-action
Part: 5 of 5
## Get Action Status

> Retrieve the status of the requested actions according to the action ID.\
> \
> **Required license:** Cortex XDR.

```yaml
paths:
  "/public_api/v1/actions/get_action_status":
    post:
      tags:
      - Response Action
      summary: Get Action Status
      description: |-
        Retrieve the status of the requested actions according to the action ID.

        **Required license:** Cortex XDR.
      operationId: postGetActionStatus
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: A dictionary containing the API request fields.
                  properties:
                    group_action_id:
                      type: integer
                      description: Action ID of the selected request.
                  required:
                  - group_action_id
              required:
              - request_data
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    description: JSON object containing the query result.
                    properties:
                      data:
                        type: object
                        properties:
                          agent_id:
                            type: string
                            enum:
                            - PENDING
                            - IN_PROGRESS
                            - CANCELLED
                            - PENDING_ABORT
                            - ABORTED
                            - EXPIRED
                            - COMPLETED_PARTIAL
                            - COMPLETED_SUCCESSFULLY
                            - FAILED
                            - TIMEOUT
        '400':
          description: Bad Request. Got an invalid JSON.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      data:
                        type: object
                        description: JSON object containing the query result.
                        additionalProperties: {}
                      errorReasons:
                        type: object
                        description: Returns all error messages the agent returns to allow for easier analysis.
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      data:
                        type: object
                        description: JSON object containing the query result.
                        additionalProperties: {}
                      errorReasons:
                        type: object
                        description: Returns all error messages the agent returns to allow for easier analysis.
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      data:
                        type: object
                        description: JSON object containing the query result.
                        additionalProperties: {}
                      errorReasons:
                        type: object
                        description: Returns all error messages the agent returns to allow for easier analysis.
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      data:
                        type: object
                        description: JSON object containing the query result.
                        additionalProperties: {}
                      errorReasons:
                        type: object
                        description: Returns all error messages the agent returns to allow for easier analysis.
        '500':
          description: Internal server error. A unified status for API communication type errors.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      data:
                        type: object
                        description: JSON object containing the query result.
                        additionalProperties: {}
                      errorReasons:
                        type: object
                        description: Returns all error messages the agent returns to allow for easier analysis.
```

## Retrieve File

> Retrieve files from selected endpoints. You can retrieve up to 20 files, from no more than 10 endpoints.\
> - Response is concatenated using AND condition (OR is not supported).\
> - Offset is the zero-based number of cases from the start of the result set.\
> \
> **Required license:** Cortex XDR.

```yaml
paths:
  "/public_api/v1/endpoints/file_retrieval":
    post:
      tags:
      - Response Action
      summary: Retrieve File
      description: |-
        Retrieve files from selected endpoints. You can retrieve up to 20 files, from no more than 10 endpoints.
        - Response is concatenated using AND condition (OR is not supported).
        - Offset is the zero-based number of cases from the start of the result set.

        **Required license:** Cortex XDR.
      operationId: post-public_api-v1-endpoints-file_retrieval
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: A dictionary containing the API request fields.
                  properties:
                    filters:
                      type: array
                      description: An array of filter fields.
                      items:
                        type: object
                        properties:
                          field:
                            type: string
                            enum:
                            - endpoint_id_list
                            description: |-
                              Identifies the field the filter must match:
                              - `endpoint_id_list`
                          operator:
                            type: string
                            enum:
                            - in
                            description: |-
                              Identifies the comparison operator you want to use for this filter. Valid keywords and values are:
                              `in`
                              - 'endpoint_id_list'
                          value:
                            type: array
                            description: |-
                              Value that this filter must match. Valid keywords:
                              - 'endpoint_id_list': List of strings.
                            items:
                              type: string
                        required:
                        - field
                        - operator
                        - value
                    files:
                      type: object
                      description: One of the operating system types must be included.
                      properties:
                        windows:
                          type: array
                          items:
                            type: string
                        linux:
                          type: array
                          items:
                            type: string
                        macos:
                          type: array
                          items:
                            type: string
                    incident_id:
                      type: string
                      description: Case ID. When included in the request, the Retrieve File action will appear in the Cortex Case View Timeline tab.
                  required:
                  - filters
                  - files
              required:
              - request_data
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    description: JSON object containing the query result.
                    properties:
                      action_id:
                        type: string
                        description: |-
                          ID of action to retrieve files from selected endpoints.
                          Response only indicates the request was successfully sent to the endpoint. To track if the file was retrieved successfully either: in the Cortex XDR console, navigate to Response > Action Center > Isolation and search for the action ID. Make sure the Action ID field is selected in the table Layout settings by selecting the three vertical dots.
                          To view the file, send a File Retrieval Details request.
                      status:
                        type: string
                      endpoints_count:
                        type: string
                        description: Number of endpoints included in the request.
        '400':
          description: Bad Request
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
        '500':
          description: Internal server error. A unified status for API communication type errors.
```

## Isolate Endpoints

> Isolate one or more endpoints in a single request. Request is limited to 1000 endpoints.\
> \
> **Required license:** Cortex XDR.

```yaml
paths:
  "/public_api/v1/endpoints/isolate":
    post:
      tags:
      - Response Action
      summary: Isolate Endpoints
      description: |-
        Isolate one or more endpoints in a single request. Request is limited to 1000 endpoints.

        **Required license:** Cortex XDR.
      operationId: post-public_api-v1-endpoints-isolate
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        description: 'Note: You can send a request with either `endpoint_id` for isolating one endpoint or `filters` for isolating more than one endpoint. You cannot use both parameters in the same call.'
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: A dictionary containing the API request fields.
                  properties:
                    filters:
                      type: array
                      description: |-
                        Array of filtered fields for isolating a number of endpoints at once.
                        Note: Only required if isolating more than one endpoint.
                      items:
                        type: object
                        properties:
                          field:
                            type: string
                            enum:
                            - endpoint_id_list
                            description: |-
                              Identifies a list the filters match. Filters are
                              based on the following keywords:
                              - `endpoint_id_list`: List of endpoint IDs.
                          operator:
                            type: string
                            enum:
                            - in
                            description: |-
                              Identifies the comparison operator you want to use for this filter. Valid keywords and values are:
                              `in`
                              - `endpoint_id_list` —List of strings
                          value:
                            type: array
                            description: |-
                              Value that this filter must match. Valid keywords:
                              - `endpoint_id_list`: List of strings
                            items:
                              type: string
                        required:
                        - field
                        - operator
                        - value
                    endpoint_id:
                      type: string
                      description: |-
                        Identifies the endpoint to isolate.
                        Note: Only required if isolating one endpoint.
                    incident_id:
                      type: string
                      description: |-
                        The case ID.
                        When included in the request, the **Isolate Endpoints action** will appear in the Cortex Case View Timeline tab.
                  required:
                  - endpoint_id
              required:
              - request_data
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    description: JSON object containing the query result.
                    properties:
                      action_id:
                        type: string
                        description: |-
                          Action ID to scan selected endpoints.
                          The response only indicates the request was successfully sent to the endpoint. To track if the isolation succeeded either:
                          - In the Cortex XDR console, navigate to **Response** > **Action Center** > **Isolation** and search for
                          the action ID. Make sure the Action ID field is
                          selected in the table Layout settings by selecting
                          the vertical ellipses.
                          - Send a [Get Action Status](https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cortex-platform/response-action#post-public_api-v1-actions-get_action_status) request.
                      endpoints_count:
                        type: string
                        description: Number of endpoints included in the request.
        '400':
          description: Bad Request. Got an invalid JSON.
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, ID, or other invalid authentication parameters.
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
        '500':
          description: Internal server error. A unified status for API communication type errors.
```

## Get triage presets

> Get all triage preset information including triage name, platform, description, created by, and triage type.> \
>> \
> **Required license:** Cortex XDR.

```yaml
paths:
  "/public_api/v1/get_triage_presets":
    post:
      tags:
      - Response Action
      summary: Get triage presets
      description: "Get all triage preset information including triage name, platform, description, created by, and triage type.\r\n\r\n**Required license:** Cortex XDR."
      operationId: post-public_api-v1-get_triage_presets
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      triage_presets:
                        type: array
                        items:
                          type: object
                          properties:
                            uuid:
                              type: string
                              description: Preset/configuration UUID
                            name:
                              type: string
                              description: Triage name
                            os:
                              type: string
                              description: 'Triage operating system/platform: `Windows` or `macOS`'
                            description:
                              type: string
                              description: Description
                            created_by:
                              type: string
                              description: Triage was created by
                            type:
                              type: string
                              description: 'Triage type: Online, Offline, Online/Offline'
```
