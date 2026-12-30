# Script Execution

Path: Cortex XSIAM APIs > Cortex Platform > Script Execution
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/script-execution
Part: 3 of 5
## Get Script Metadata

> Get the full definitions of a specific script in the scripts library.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/scripts/get_script_metadata":
    post:
      tags:
      - Script execution
      summary: Get Script Metadata
      description: |-
        Get the full definitions of a specific script in the scripts library.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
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
                      description: Unique identifier of the script, returned by the [Get Scripts](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/script-execution#post-public_api-v1-scripts-get_scripts) API per script.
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

## Get Script Execution Status

> Retrieve the status of a script execution action.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/scripts/get_script_execution_status":
    post:
      tags:
      - Script execution
      summary: Get Script Execution Status
      description: |-
        Retrieve the status of a script execution action.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: postGetScriptExecutionStatus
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
                      general_status:
                        type: string
                        description: General status of the action, considering the status of all the endpoints.
                      endpoints_pending:
                        type: integer
                        description: Number of endpoints in pending status.
                      endpoints_canceled:
                        type: integer
                        description: Number of endpoints in 'canceled' status.
                      endpoints_in_progress:
                        type: integer
                        description: Number of endpoints in 'in progress' status.
                      endpoints_timeout:
                        type: integer
                        description: Number of endpoints in 'timeout' status.
                      endpoints_failed:
                        type: integer
                        description: Number of endpoints in 'failed' status.
                      endpoints_completed_successfully:
                        type: integer
                        description: Number of endpoints in 'completed successfully' status.
                      endpoints_pending_abort:
                        type: integer
                        description: Number of endpoints in 'pending abort' status.
                      endpoints_aborted:
                        type: integer
                        description: Number of endpoints in 'aborted' status.
                      endpoints_expired:
                        type: integer
                        description: Number of endpoints in 'expired' status.
                      error_message:
                        type: string
                        description: Error message regarding permissions for running APIs or stating that the action doesn’t exist.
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

