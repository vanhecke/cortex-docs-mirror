# Attack Surface Management

Path: Cortex Cloud APIs > Cortex Platform > Attack Surface Management
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/attack-surface-management
Part: 4 of 5
## Upload assets to the inventory

> Upload domains (paid-level domains (PLD) and subdomains) and IPv4 address ranges. You can upload up to 500 IP address ranges or domains in each request.\
> \
> You must assign the uploaded assets to at least one attributed organization by using the `attributed_organizations` field. The `business_units` field is no longer supported on this endpoint.\
> \
> You must have **Instance Administrator** permissions to run this endpoint.\
> \
> **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management, with the ASM add-on.

```yaml
paths:
  "/public_api/v1/asm_management/upload_asm_data":
    post:
      summary: Upload assets to the inventory
      description: |-
        Upload domains (paid-level domains (PLD) and subdomains) and IPv4 address ranges. You can upload up to 500 IP address ranges or domains in each request.

        You must assign the uploaded assets to at least one attributed organization by using the `attributed_organizations` field. The `business_units` field is no longer supported on this endpoint.

        You must have **Instance Administrator** permissions to run this endpoint.

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management, with the ASM add-on.
      operationId: post-public_api-v1-asm_management-upload_asm_data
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
        description: The assets to upload and the attributed organizations to assign them to.
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: A dictionary containing the API request fields.
                  properties:
                    request_type:
                      type: string
                      enum:
                      - Addition
                      description: The action to take on the specified assets. Currently only `addition` is supported, to add the assets to the inventory.
                    asset_type:
                      type: string
                      enum:
                      - ip_range
                      - domain
                      description: The type of asset being added.
                    asset_identifiers:
                      type: array
                      description: |
                        A list of one or more assets you want to add to the inventory in the specified asset type.
                        For IP ranges, the accepted format is first-last or CIDR format.
                        Individual IP addresses can be listed using either CIDR notation (for example, 8.8.8.8/32) or first-last format (for example, 8.8.8.8-8.8.8.8).
                      items:
                        type: string
                    attributed_organizations:
                      type: array
                      minItems: 1
                      description: List of one or more attributed organization IDs or names to assign the uploaded assets to. You can pass an ID with or without the `AO:` prefix. If an attributed organization name contains a comma, use its ID instead. To list attributed organization IDs and names, use the Get attributed organizations endpoint.
                      items:
                        type: string
                  required:
                  - request_type
                  - asset_type
                  - asset_identifiers
                  - attributed_organizations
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
                    type: string
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Payment Required
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
      tags:
      - Attack surface management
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

## Remove Assets

> Remove certificates, domains (paid-level domains and subdomains), and IPv4 address ranges from your inventory. Remove up to 500 certificates, domains, or IP ranges per request.\
> \
> Removed assets appear the Asset Uploads/Removals table with the status **Removed**. Within 24 hours of submitting your request, assets are removed from the inventory. Within a few days, related cases, alerts, and services are also removed.\
> You cannot remove an asset that was uploaded in a previous upload request. \
> \
> When you remove a paid-level domain, related subdomains are also removed. When you remove an IPv4 range, the individual IPv4 addresses in that range are also removed.\
> \
> Required role: Instance Admin \
> \
> **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management, with the ASM add-on.

```yaml
paths:
  "/public_api/v1/asm_management/remove_asm_data":
    post:
      summary: Remove Assets
      description: "Remove certificates, domains (paid-level domains and subdomains), and IPv4 address ranges from your inventory. Remove up to 500 certificates, domains, or IP ranges per request.\n\nRemoved assets appear the Asset Uploads/Removals table with the status **Removed**. Within 24 hours of submitting your request, assets are removed from the inventory. Within a few days, related cases, alerts, and services are also removed.\nYou cannot remove an asset that was uploaded in a previous upload request. \n\nWhen you remove a paid-level domain, related subdomains are also removed. When you remove an IPv4 range, the individual IPv4 addresses in that range are also removed.\n\nRequired role: Instance Admin \n\n**Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management, with the ASM add-on."
      operationId: post-public_api-v1-asm_management-remove_asm_data
      parameters:
      - name: authorization
        in: header
        description: "{api-key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api-key-id}"
        required: true
        schema:
          type: string
      requestBody:
        description: The assets to remove.
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: A dictionary containing the API request fields.
                  properties:
                    asset_type:
                      type: string
                      enum:
                      - certificate
                      - domain
                      - ip_range
                      description: The type of asset being removed.
                    asset_identifiers:
                      type: array
                      description: "A list of one or more assets you want to add to the inventory. Note the following:\n- All assets in a request must be of the same asset type.\n- For IP ranges, the accepted format is first-last or CIDR format. \n- Individual IP addresses can be listed using either CIDR notation (for example, 8.8.8.8/32) or first-last format (for example, 8.8.8.8-8.8.8.8)."
                      items:
                        type: string
                  required:
                  - asset_type
                  - asset_identifiers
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
                    type: string
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
        '401':
          description: Unauthorized. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
        '403':
          description: Forbidden access.  The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
        '422':
          description: 'Unprocessable Entity '
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/Error"
        '500':
          description: Internal Server Error. A unified status for API communication type errors.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
      tags:
      - Attack surface management
components:
  schemas:
    DefaultApiErrorResponse:
      type: object
      properties:
        reply:
          description: The query results upon error.
          allOf:
          - "$ref": "#/components/schemas/GenericReply"
      required:
      - reply
    GenericReply:
      type: object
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
    Error:
      type: object
      properties:
        code:
          type: integer
          description: Error code
        status:
          type: string
          description: Error name
        message:
          type: string
          description: Error message
        errors:
          type: object
          description: Errors
```

