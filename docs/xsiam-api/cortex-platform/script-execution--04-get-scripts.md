# Script Execution

Path: Cortex XSIAM APIs > Cortex Platform > Script Execution
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/script-execution
Part: 4 of 5
## Get Scripts

> Get a list of scripts available in the scripts library.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/scripts/get_scripts":
    post:
      tags:
      - Script execution
      summary: Get Scripts
      description: |-
        Get a list of scripts available in the scripts library.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: postGetScripts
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
        description: You can send a request to retrieve either **all** or **filtered** results.
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: |-
                    A dictionary containing the API request fields.
                    An empty dictionary returns all results.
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
                            - name
                            - description
                            - created_by
                            - script_uid
                            - modification_date
                            - windows_supported
                            - linux_supported
                            - macos_supported
                            - is_high_risk
                            description: |-
                              Identifies a list the filters match. Filters are based on the following keywords:
                              - `name`: String of the script name.
                              - `description`: String of the script description.
                              - `created_by`: String of the user name of who created the script.
                              - `script_uid`: GUID, global ID of the script, used to identify the script when executing.
                              - `modification_date`: Timestamp of when the script was last modified.
                              - `windows_supported`: Whether the script can be executed on Windows operating system.
                              - `linux_supported`: Whether the script can be executed on Linux operating system.
                              - `macos_supported`: Whether the script can be executed on Mac operating system.
                              - `is_high_risk`: Whether the script has a high-risk outcome.
                          operator:
                            type: string
                            enum:
                            - in
                            - gte
                            - lte
                            description: |-
                              String that identifies the comparison operator you want to use for this filter. Valid keywords and values are:
                              `in`
                              - `name`, `description`, `created_by`, `script_uid`, `windows_supported`, `linux_supported`, `macos_supported`, `is_high_risk`: List of strings.
                              `gte` / `lte`
                              - `modification_date`: Integer in timestamp epoch milliseconds.
                          value:
                            description: Value that this filter must match.
                            oneOf:
                            - type: array
                              items:
                                type: string
                            - type: boolean
                            - type: integer
                        required:
                        - field
                        - operator
                        - value
                  required:
                  - filters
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
                      total_count:
                        type: integer
                        description: Number of total results of this filter without paging.
                      result_count:
                        type: integer
                        description: Number of scripts returned as result.
                      scripts:
                        type: array
                        description: An array of scripts.
                        items:
                          type: object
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
                              description: GUID, global ID of the script, used to identify the script when executing.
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

## Get Script Execution Results

> Retrieve the results of a script execution action.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/scripts/get_script_execution_results":
    post:
      tags:
      - Script execution
      summary: Get Script Execution Results
      description: |-
        Retrieve the results of a script execution action.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: postGetScriptExecutionResults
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
                    action_id:
                      type: string
                      description: Action ID. This can be found in the Cortex XDR console **Response** > **Action Center** > **Action ID** field.
                  required:
                  - action_id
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
                      script_name:
                        type: string
                        description: Name of the script executed.
                      script_description:
                        type: string
                        description: Description of the script executed.
                      script_parameters:
                        type: array
                        description: For each input parameter used in this execution, an array of `name` and `value`.
                        items:
                          type: object
                      date_created:
                        type: string
                        description: Timestamp in which the action was initiated.
                      scope:
                        type: string
                        description: Number of endpoints included in this action according to the filter used to select them.
                      error_message:
                        type: string
                        description: Error message regarding permissions for running APIs.
                      results:
                        type: array
                        description: For each endpoint Cortex XDR displays any returned value by the script. The number of the results and their name are dynamic per script.
                        items:
                          type: object
                          properties:
                            endpoint_name:
                              type: string
                              description: Endpoint name.
                            endpoint_ip_address:
                              type: array
                              description: Endpoint IP address.
                              items:
                                type: string
                            endpoint_status:
                              type: string
                              description: Endpoint status.
                            domain:
                              type: string
                              description: Domain to which the endpoint belongs.
                            endpoint_id:
                              type: string
                              description: Endpoint ID.
                            execution_status:
                              type: string
                              description: Execution status of this endpoint.
                            standard_output:
                              description: The STDOUT + STDERR logged by the script during this execution.
                            retrieved_files:
                              type: integer
                              description: Number of successfully retrieved files.
                            failed_files:
                              type: integer
                              description: Number of files failed to retrieve.
                            retention_date:
                              description: Timestamp of when the retrieved files will be deleted from the server.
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

## Get Script Execution Result Files

> Get the files retrieved from a specific endpoint during a script execution.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/scripts/get_script_execution_results_files":
    post:
      tags:
      - Script execution
      summary: Get Script Execution Result Files
      description: |-
        Get the files retrieved from a specific endpoint during a script execution.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: postGetScriptExecutionResultsFiles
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
                    action_id:
                      type: string
                      description: Identifier of the action, can be found in Cortex XDR console **Response** > **Action Center** > **Action ID** field.
                    endpoint_id:
                      type: string
                      description: Endpoint ID.
                  required:
                  - action_id
                  - endpoint_id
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
                        type: string
                        description: A signed public link to a zip file containing the retrieved files. Link expires after 10 minutes.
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

