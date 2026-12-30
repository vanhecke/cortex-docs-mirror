# Playbooks

Path: Cortex AgentiX APIs > Cortex Agentix > Playbooks
Source: https://cortex-docs.paloaltonetworks.com/agentix-api/cortex-agentix/playbooks
Server: https://api-yourfqdn
API version: Cortex AgentiX
APIs for managing playbooks

## Get a playbook

>  Get a playbook by filtering based on its name or ID. The playbook's YAML is returned in a ZIP file.\
> \
>  Requires the granular RBAC permission for this feature.

```yaml
paths:
  "/public_api/v1/playbooks/get":
    post:
      tags:
      - Playbooks
      summary: Get a playbook
      description: |2-
         Get a playbook by filtering based on its name or ID. The playbook's YAML is returned in a ZIP file.

         Requires the granular RBAC permission for this feature.
      operationId: post-public_api-v1-playbooks-get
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
                    filter:
                      type: object
                      description: Filter fields.
                      properties:
                        field:
                          type: string
                          enum:
                          - id
                          - name
                          description: "Identifies the playbook field the filter is matching. Filters are based on the following keywords:\r\n- `name`: Playbook name\r\n- `id`: Playbook ID"
                        value:
                          type: string
                          description: Value that this filter must match.
              required:
              - request_data
      responses:
        '200':
          description: OK
```

## Insert or update playbooks

> Add or update a playbook by passing the YAML in a ZIP file.\
> \
> Requires the granular RBAC permission for this feature.

```yaml
paths:
  "/public_api/v1/playbooks/insert":
    post:
      tags:
      - Playbooks
      summary: Insert or update playbooks
      description: |-
        Add or update a playbook by passing the YAML in a ZIP file.

        Requires the granular RBAC permission for this feature.
      operationId: post-public_api-v1-playbooks-insert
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
          multipart/form-data:
            schema:
              type: object
              properties:
                file:
                  type: string
                  format: binary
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
                    description: The number of playbooks identified and attempted to be added.
                  objects:
                    type: object
                    properties:
                      failures_items:
                        type: array
                        description: This field in the response indicates that the playbook IDs listed failed to be added.
                        items:
                          type: object
                          properties:
                            error:
                              type: string
                              description: Error message.
                            id:
                              type: string
                              description: Playbook ID of the playbook that failed to be added.
```

## Delete a playbook

> Delete a playbook by filtering based on its name or ID.\
> \
> Requires the granular RBAC permission for this feature.

```yaml
paths:
  "/public_api/v1/playbooks/delete":
    post:
      tags:
      - Playbooks
      summary: Delete a playbook
      description: |-
        Delete a playbook by filtering based on its name or ID.

        Requires the granular RBAC permission for this feature.
      operationId: post-public_api-v1-playbooks-delete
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
                    filter:
                      type: object
                      description: Filter fields.
                      properties:
                        field:
                          type: string
                          enum:
                          - id
                          - name
                          description: "Identifies the playbook field the filter is matching. Filters are based on the following keywords:\r\n- `name`: Playbook name\r\n- `id`: Playbook ID"
                        value:
                          type: string
                          description: Value that this filter must match.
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
                  objects_count:
                    type: integer
                    description: The number of playbooks identified and attempted to be deleted.
                  objects:
                    type: object
                    properties:
                      failures_items:
                        type: array
                        description: This field in the response indicates that the playbook IDs listed failed to be deleted.
                        items:
                          type: object
                          properties:
                            error:
                              type: string
                              description: Error message.
                            id:
                              type: string
                              description: Playbook ID of the playbook that failed to be deleted.
                      succeeded_items:
                        type: array
                        description: This field in the response indicates that the playbook IDs listed were successfully deleted.
                        items:
                          type: object
                          properties:
                            id:
                              type: string
                              description: Playbook ID of the playbook that was successfully deleted.
```
