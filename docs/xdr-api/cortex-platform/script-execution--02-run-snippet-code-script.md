# Script Execution

Path: Cortex XDR 6.x APIs > Cortex Platform > Script Execution
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/cortex-platform/script-execution
Part: 2 of 4
## Run Snippet Code Script

> Initiate a new endpoint script execution action using provided snippet code. Cortex XDR supports sending your request in Base64.\
> \
> **Required license:** Cortex XDR.

```yaml
paths:
  "/public_api/v1/scripts/run_snippet_code_script":
    post:
      tags:
      - Script execution
      summary: Run Snippet Code Script
      description: |-
        Initiate a new endpoint script execution action using provided snippet code. Cortex XDR supports sending your request in Base64.

        **Required license:** Cortex XDR.
      operationId: postRunSnippetCodeScript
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
                      description: An array of filter fields for running the script on a number of endpoints at once.
                      items:
                        type: object
                        properties:
                          field:
                            type: string
                            enum:
                            - endpoint_id_list
                            description: |-
                              String that identifies a list the filters match. Filters are based on the following keywords:
                              - `endpoint_id_list`: List of endpoint IDs.
                          operator:
                            type: string
                            enum:
                            - in
                            description: |-
                              String that identifies the comparison operator you want to use for this filter. Valid keywords and values are:
                              `in`
                              - `endpoint_id_list`: List of strings
                          value:
                            type: array
                            description: Value that this filter must match.
                            items:
                              type: string
                        required:
                        - field
                        - operator
                        - value
                    timeout:
                      type: integer
                      description: The timeout in seconds for this execution. Default value is 600.
                      default: 600
                    snippet_code:
                      type: string
                      description: Section of a script you want to initiate on an endpoint.
                    incident_id:
                      type: string
                      description: |-
                        Case ID.
                        When included in the request, the **Run Snippet Code Script** action will appear in the **Cortex Case View Timeline** tab.
                  required:
                  - filters
                  - snippet_code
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
                      action_id:
                        type: string
                        description: " ID of the action initiated. ID will be used as a reference to track in the action center."
                      endpoints_count:
                        type: integer
                        description: Number of endpoints the action was initiated on.
        '400':
          description: Bad Request. Got an invalid JSON.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal server error. A unified status for API communication type errors.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```

## Run Script

> Initiate a new endpoint script execution action using a script from the script library. The script can be run on up to 1000 endpoints.\
> \
> **Required license:** Cortex XDR.

```yaml
paths:
  "/public_api/v1/scripts/run_script":
    post:
      tags:
      - Script execution
      summary: Run Script
      description: |-
        Initiate a new endpoint script execution action using a script from the script library. The script can be run on up to 1000 endpoints.

        **Required license:** Cortex XDR.
      operationId: postRunScript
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
                      description: Array of filter fields for running the script on a number of endpoints at once.
                      items:
                        type: object
                        properties:
                          field:
                            type: string
                            enum:
                            - endpoint_id_list
                            description: |-
                              String that identifies a list the filters match. Filters are based on the following keywords:
                              - `endpoint_id_list`: List of endpoint IDs.
                          operator:
                            type: string
                            enum:
                            - in
                            description: |-
                              String that identifies the comparison operator you want to use for this filter. Valid keywords and values are:
                              `in`
                              - `endpoint_id_list`: List of strings
                            default: in
                          value:
                            type: array
                            description: Value that this filter must match.
                            items:
                              type: string
                        required:
                        - field
                        - operator
                        - value
                    script_uid:
                      type: string
                      description: GUID, unique identifier of the script, returned by the [Get Scripts](https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cortex-platform/script-execution#post-public_api-v1-scripts-get_scripts) API per script.
                    parameters_values:
                      type: object
                      description: |-
                        Dictionary containing the parameter name, `key`, and its value for this execution, `value`.

                        You can obtain these values by running [Get Script Metadata](https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cortex-platform/script-execution#post-public_api-v1-scripts-get_script_metadata) API.
                      properties:
                        x:
                          type: string
                        "y":
                          type: integer
                      required:
                      - x
                      - "y"
                    timeout:
                      type: integer
                      description: Timeout in seconds for this execution. Default value is 600.
                      default: 600
                    incident_id:
                      type: string
                      description: |-
                        Case ID.
                        When included in the request, the **Run Script** action will appear in the **Cortex Case View Timeline** tab.
                  required:
                  - filters
                  - script_uid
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
                      action_id:
                        type: integer
                        description: ID of the action initiated. ID will be used as a reference to track in the action center.
                      endpoints_count:
                        type: integer
                        description: Number of endpoints the action was initiated on.
                      status:
                        type: integer
                        description: |-
                          Integer representing whether the action:
                          - 1: succeeded
                          - 0: failed
        '400':
          description: Bad Request. Got an invalid JSON.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal server error. A unified status for API communication type errors.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```

## Get Script Metadata

> Get the full definitions of a specific script in the scripts library.\
> \
> **Required license:** Cortex XDR.

```yaml
paths:
  "/public_api/v1/scripts/get_script_metadata":
    post:
      tags:
      - Script execution
      summary: Get Script Metadata
      description: |-
        Get the full definitions of a specific script in the scripts library.

        **Required license:** Cortex XDR.
      operationId: postGetScriptMetadata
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
                    script_uid:
                      type: string
                      description: Unique identifier of the script, returned by the [Get Scripts](https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cortex-platform/script-execution#post-public_api-v1-scripts-get_scripts) API per script.
                  required:
                  - script_uid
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
                      script_id:
                        type: string
                        description: Script ID.
                      name:
                        type: string
                        description: Name of script.
                      description:
                        type: string
                        description: Description of script.
                      modification_date:
                        type: integer
                        description: Timestamp of when the script was last modified.
                      created_by:
                        type: string
                        description: Name of the user who created the script.
                      is_high_risk:
                        type: boolean
                        description: Whether the script has a high-risk outcome.
                      windows_supported:
                        type: boolean
                        description: Whether the script can be executed on Windows OS.
                      linux_supported:
                        type: boolean
                        description: Whether the script can be executed on Linux OS.
                      macos_supported:
                        type: boolean
                        description: Whether the script can be executed on macOS.
                      script_uid:
                        type: string
                        description: GUID, global ID of the script, used toidentify the script when executing.
                      entry_point:
                        type: string
                        description: name of the entry point selected for the script defined as `run`.
                      script_input:
                        type: array
                        items:
                          type: object
                          properties:
                            name:
                              type: string
                            type:
                              type: string
                            friendly_name:
                              type: string
                      script_output_type:
                        type: string
                        enum:
                        - auto_detect
                        - dictionary
                        - number_list
                        - number
                        - string
                        - string_list
                        - boolean_list
                        - ip
                        - ip_list
                        - boolean
                        description: Type of output.
                      script_output_dictionary_definitions:
                        type: array
                        description: |-
                          When the `script_output_type` is a dictionary an array with `friendly_name`, `name`, and `type` for each output is returned.
                          The field is empty in all other cases.
                        items:
                          type: object
                          properties:
                            friendly_name:
                              type: string
                            name:
                              type: string
                            type:
                              type: string
        '400':
          description: Bad Request. Got an invalid JSON.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal server error. A unified status for API communication type errors.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```

