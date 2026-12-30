# Scripts

Path: Cortex Cloud APIs > Cortex Platform > Scripts
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/scripts
Server: https://api-yourfqdn
API version: Cortex Cloud 2.3
APIs for managing scripts

## Get a script

>  Get a script by filtering based on its name or ID. The script's YAML is returned in a ZIP file.\
> \
>  Requires the granular RBAC permission for this feature.

```yaml
paths:
  "/public_api/v1/scripts/get":
    post:
      summary: Get a script
      tags:
      - Scripts
      responses:
        '200':
          description: OK
          content:
            application/zip:
              schema:
                type: object
      operationId: post-public_api-v1-scripts-get
      description: |2-
         Get a script by filtering based on its name or ID. The script's YAML is returned in a ZIP file.

         Requires the granular RBAC permission for this feature.
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      requestBody:
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  type: object
                  properties:
                    filter:
                      type: object
                      description: Filter fields.
                      properties:
                        field:
                          enum:
                          - id
                          - name
                          description: "Identifies the script field the filter is matching. Filters are based on the following keywords:\r\n- `name`: Script name\r\n- `id`: Script ID"
                        value:
                          type: string
                          description: Value that this filter must match.
```

## Insert or update a script

> Update or add a script by passing the YAML in a ZIP file.\
> \
> Requires the granular RBAC permission for this feature.

```yaml
paths:
  "/public_api/v1/scripts/insert":
    post:
      summary: Insert or update a script
      tags:
      - Scripts
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  objects_count:
                    type: integer
                    description: The number of scripts identified and attempted to be added.
                  objects:
                    type: object
                    properties:
                      failures_items:
                        type: array
                        description: This field in the response indicates that the script IDs listed failed to be added.
                        items:
                          type: object
                          properties:
                            error:
                              type: string
                              description: Error message.
                            id:
                              type: string
                              description: Script ID of the script that failed to be added.
      operationId: post-public_api-v1-scripts-insert
      description: |-
        Update or add a script by passing the YAML in a ZIP file.

        Requires the granular RBAC permission for this feature.
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      requestBody:
        content:
          multipart/form-data:
            schema:
              type: object
              properties:
                file:
                  type: string
                  format: binary
                  description: The script in YAML in a zipped file.
```

## Delete a script

> Delete a script by filtering based on its name or ID.\
> \
> Requires the granular RBAC permission for this feature.

```yaml
paths:
  "/public_api/v1/scripts/delete":
    post:
      summary: Delete a script
      tags:
      - Scripts
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  objects_count:
                    type: integer
                    description: The number of scripts identified and attempted to be deleted.
                  objects:
                    type: object
                    properties:
                      failures_items:
                        type: array
                        description: This field in the response indicates that the script IDs listed failed to be deleted.
                        items:
                          type: object
                          properties:
                            error:
                              type: string
                              description: Error message.
                            id:
                              type: string
                              description: Script ID of the script that failed to be deleted.
                      succeeded_items:
                        type: array
                        description: This field in the response indicates that the script IDs listed were successfully deleted.
                        items:
                          type: object
                          properties:
                            id:
                              type: string
                              description: Script ID of the script that was successfully deleted.
      operationId: post-public_api-v1-scripts-delete
      description: |-
        Delete a script by filtering based on its name or ID.

        Requires the granular RBAC permission for this feature.
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      requestBody:
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  type: object
                  properties:
                    filter:
                      type: object
                      description: Filter fields.
                      properties:
                        field:
                          enum:
                          - id
                          - name
                          description: "Identifies the playbook field the filter is matching. Filters are based on the following keywords:\r\n- `name`: Playbook name\r\n- `id`: Playbook ID"
                        value:
                          type: string
                          description: Value that this filter must match.
```
