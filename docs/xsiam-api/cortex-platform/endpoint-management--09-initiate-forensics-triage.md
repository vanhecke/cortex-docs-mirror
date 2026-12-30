# Endpoint Management

Path: Cortex XSIAM APIs > Cortex Platform > Endpoint Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/endpoint-management
Part: 9 of 19
## Initiate Forensics Triage

> Initiate forensics triage for the specified agents.\
> - Maximum of 10 concurrent triage actions at a time.\
> - Specified agents must have Forensics License enabled.\
> - Specified agents must be the same OS, Windows or macOS, but not a mixture of both.\
> - Specified configuration must have type "Online = True".\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

```yaml
paths:
  "/public_api/v1/triage_endpoint":
    post:
      tags:
      - Endpoint Management
      summary: Initiate Forensics Triage
      description: |-
        Initiate forensics triage for the specified agents.
        - Maximum of 10 concurrent triage actions at a time.
        - Specified agents must have Forensics License enabled.
        - Specified agents must be the same OS, Windows or macOS, but not a mixture of both.
        - Specified configuration must have type "Online = True".

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.
      operationId: post-public_api-v1-triage_endpoint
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
                    agent_ids:
                      type: array
                      description: 'List of agents to run forensics triage on. '
                      items:
                        type: string
                    collector_uuid:
                      type: string
                      description: UUID of the triage configuration. If none is specified, the default configuration is used for this action.
                  required:
                  - agent_ids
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
                    properties:
                      group_action_id:
                        type: integer
                        description: Unique ID for triage action.
                      successful_agent_ids:
                        type: array
                        description: List of agent IDs that successfully received the triage action.
                        items:
                          type: string
                      unsuccessful_agent_ids:
                        type: array
                        description: List of agent IDs that did not successfully receive the triage action.
                        items:
                          type: object
        '400':
          description: Bad Request
        '401':
          description: Unauthorized
        '402':
          description: Payment Required
        '403':
          description: Forbidden
        '500':
          description: Internal Server Error
```

## Delete agent installation packages

> Delete an agent installation package. The distribution ID is required and can be found in the Create distributions API response or in the **Agent Installations** screen in the Cortex Console.\
> \
> **Note: ** Once you delete an installation package, it prevents new agents using the package, including VDI, from registering. \
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

```yaml
paths:
  "/public_api/v1/distributions/delete":
    post:
      tags:
      - Endpoint Management
      summary: Delete agent installation packages
      description: "Delete an agent installation package. The distribution ID is required and can be found in the [Create distributions](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-distributions-create) API response or in the **Agent Installations** screen in the Cortex Console.\n\n**Note: ** Once you delete an installation package, it prevents new agents using the package, including VDI, from registering. \n\n**Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on."
      operationId: post-public_api-v1-distributions-delete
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
                    distribution_id:
                      type: string
                      description: Installation package distribution ID.
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: boolean
                    description: Whether the deletion was successful.
```

## Delete Tags Permanently

> Permanently delete one or more endpoint tags from the system. Tags that are currently assigned to endpoints cannot be deleted. A maximum of 10 tags can be deleted per API call.\
> \
> **Required role:** Admin\
> \
> **Required license:** Cortex XSIAM Premium, or any Cortex XSIAM product with the Cloud Runtime Security or Cloud Posture Security add-ons.

```yaml
paths:
  "/public_api/v1/tags/agents/delete_permanently":
    post:
      tags:
      - Endpoint Management
      summary: Delete Tags Permanently
      operationId: postDeletePermanently
      description: |-
        Permanently delete one or more endpoint tags from the system. Tags that are currently assigned to endpoints cannot be deleted. A maximum of 10 tags can be deleted per API call.

        **Required role:** Admin

        **Required license:** Cortex XSIAM Premium, or any Cortex XSIAM product with the Cloud Runtime Security or Cloud Posture Security add-ons.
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
              required:
              - request_data
              properties:
                request_data:
                  type: object
                  required:
                  - tags
                  properties:
                    tags:
                      type: array
                      description: List of tag names to permanently delete from the system.
                      maxItems: 10
                      items:
                        type: string
                    reason:
                      type: string
                      description: Reason for deleting the tags.
                      minLength: 20
                      maxLength: 200
      responses:
        '200':
          description: Successful response — tags were permanently deleted from the system.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      message:
                        type: string
                        description: Success message confirming the tags were deleted.
        '400':
          description: Bad Request. The request failed validation or the specified tags could not be deleted.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      err_code:
                        type: integer
                      err_msg:
                        type: string
                        description: Error message describing why the tags could not be deleted.
                      err_extra:
                        type: string
                        description: Additional error context.
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Unauthorized access. Missing required license.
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
          description: Internal server error.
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

