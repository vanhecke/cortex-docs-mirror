# Script Execution

Path: Cortex XDR 6.x APIs > Cortex Platform > Script Execution
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/cortex-platform/script-execution
Part: 4 of 4
## Get Script Execution Results

> Retrieve the results of a script execution action.\
> \
> **Required license:** Cortex XDR.

```yaml
paths:
  "/public_api/v1/scripts/get_script_execution_results":
    post:
      tags:
      - Script execution
      summary: Get Script Execution Results
      description: |-
        Retrieve the results of a script execution action.

        **Required license:** Cortex XDR.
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
> **Required license:** Cortex XDR.

```yaml
paths:
  "/public_api/v1/scripts/get_script_execution_results_files":
    post:
      tags:
      - Script execution
      summary: Get Script Execution Result Files
      description: |-
        Get the files retrieved from a specific endpoint during a script execution.

        **Required license:** Cortex XDR.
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

## Get Script Code

> Get the code of a specific script in the script library.\
> \
> **Required license:** Cortex XDR.

```yaml
paths:
  "/public_api/v1/scripts/get_script_code":
    post:
      tags:
      - Script execution
      summary: Get Script Code
      description: |-
        Get the code of a specific script in the script library.

        **Required license:** Cortex XDR.
      operationId: postGetScriptCode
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
                    type: string
                    description: JSON object containing the query result.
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
