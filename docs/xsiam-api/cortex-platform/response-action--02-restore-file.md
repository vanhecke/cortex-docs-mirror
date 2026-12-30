# Response Action

Path: Cortex XSIAM APIs > Cortex Platform > Response Action
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/response-action
Part: 2 of 6
## Restore File

> Restore a quarantined file on a requested endpoints.\
> When filtering by multiple fields:\
> - Response is concatenated using AND condition (OR is not supported).\
> - Maximum result set size is 100.\
> - Offset is the zero-based number of cases from the start of the result set.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

```yaml
paths:
  "/public_api/v1/endpoints/restore":
    post:
      tags:
      - Response Action
      summary: Restore File
      description: |-
        Restore a quarantined file on a requested endpoints.
        When filtering by multiple fields:
        - Response is concatenated using AND condition (OR is not supported).
        - Maximum result set size is 100.
        - Offset is the zero-based number of cases from the start of the result set.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.
      operationId: postRestore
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
                    file_hash:
                      type: string
                      description: String that represents the file in hash. Hash must be a valid SHA256.
                    endpoint_id:
                      type: string
                      description: |-
                        String that represents the endpoint ID.
                        Note: if it is not specified, the request will run restore on all endpoints which relate to the quarantined file you defined.
                    incident_id:
                      type: integer
                      description: |-
                        String representing the case ID.
                        When included in the request, the Restore File action will appear in the Cortex Case View Timeline tab.
                  required:
                  - file_hash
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
                    properties:
                      action_id:
                        type: string
                      endpoints_count:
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

## File Retrieval Details

> View the API required to call in order to download the file retrieved by the Retrieve File API request according to the action ID.\
> \
> The response contains a file hash you need to download and then unzip to view:\
> 1. Download the file.\
> \
> <!--\
> title: "Request Example"\
> -->\
> ``` curl\
> curl -XPOST "https://api-{fqdn}/public_api/v1/download/<api_value>" \
> -H "x-xdr-auth-id:{API_KEY_ID}"  \
> -H "Authorization:{API_KEY}" \
> -H 'Content-Type:application/json' \
> --output /tmp/file.zip\
> ```\
> 2. Unzip the file: `unzip /tmp/file.zip`\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

````yaml
paths:
  "/public_api/v1/actions/file_retrieval_details":
    post:
      tags:
      - Response Action
      summary: File Retrieval Details
      description: "View the API required to call in order to download the file retrieved by the [Retrieve File](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/response-action#post-public_api-v1-endpoints-file_retrieval) API request according to the action ID.\n\nThe response contains a file hash you need to download and then unzip to view:\n1. Download the file.\n\n<!--\ntitle: \"Request Example\"\n-->\n``` curl\ncurl -XPOST \"https://api-{fqdn}/public_api/v1/download/<api_value>\" \n-H \"x-xdr-auth-id:{API_KEY_ID}\"  \n-H \"Authorization:{API_KEY}\" \n-H 'Content-Type:application/json' \n--output /tmp/file.zip\n```\n2. Unzip the file: `unzip /tmp/file.zip`\n\n**Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on."
      operationId: postFileRetrievalDetails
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
                      type: string
                      description: The action ID of the [Retrieve File](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/response-action#post-public_api-v1-endpoints-file_retrieval) API response.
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
                    properties:
                      data:
                        type: object
                        properties:
                          endpoint_ID:
                            type: string
                            description: API required to call in order to download the retrieved result.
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
````

## Allow List Files

> Add files which do not exist in the allow or block lists to an allow list.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

```yaml
paths:
  "/public_api/v1/hash_exceptions/allowlist":
    post:
      tags:
      - Response Action
      summary: Allow List Files
      description: |-
        Add files which do not exist in the allow or block lists to an allow list.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.
      operationId: postAllowlist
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
                    hash_list:
                      type: array
                      description: A list of hashed files you want to add to the allow list. Hash must be a valid SH256.
                      items:
                        type: string
                    comment:
                      type: string
                      description: Additional information regarding the action.
                    incident_id:
                      type: integer
                      description: |-
                        The case ID related to the hash.
                        When included in the request, the **Allow List** action will appear in the **Cortex Case View Timeline** tab.
                  required:
                  - hash_list
              required:
              - request_data
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: boolean
                description: true=File successfully added to the allow list.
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

## Get Quarantine Status

> Retrieve the quarantine status for specified files.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

```yaml
paths:
  "/public_api/v1/quarantine/status":
    post:
      tags:
      - Response Action
      summary: Get Quarantine Status
      description: |-
        Retrieve the quarantine status for specified files.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.
      operationId: postStatus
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
                  properties:
                    files:
                      type: array
                      description: Array of endpoint IDs, filepaths, and file hash.
                      items:
                        type: object
                        properties:
                          endpoint_id:
                            type: string
                            description: Endpoint ID
                          file_path:
                            type: string
                            description: File hash. Must be a valid SHA256.
                          file_hash:
                            type: string
                            description: File path.
                  required:
                  - files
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
                    type: array
                    items:
                      type: object
                      properties:
                        endpoint_id:
                          type: string
                          description: Endpoint ID.
                        file_path:
                          type: string
                          description: File path.
                        file_hash:
                          type: string
                          description: File hash.
                        status:
                          type: boolean
                          description: |-
                            The file's status.
                            True: The file is quarantined.
                            False: The file is not quarantined.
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

