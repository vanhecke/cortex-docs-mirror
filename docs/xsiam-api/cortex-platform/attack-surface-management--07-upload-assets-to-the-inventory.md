# Attack Surface Management

Path: Cortex XSIAM APIs > Cortex Platform > Attack Surface Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/attack-surface-management
Part: 7 of 10
## Upload assets to the inventory

> Upload domains (paid-level domains (PLD) and subdomains) and IPv4 address ranges. You can upload up to 500 IP address ranges or domains in each request.\
> \
> You must assign the uploaded assets to at least one attributed organization by using the `attributed_organizations` field. The `business_units` field is no longer supported on this endpoint.\
> \
> You must have **Instance Administrator** permissions to run this endpoint.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

```yaml
paths:
  "/public_api/v1/asm_management/upload_asm_data":
    post:
      summary: Upload assets to the inventory
      description: |-
        Upload domains (paid-level domains (PLD) and subdomains) and IPv4 address ranges. You can upload up to 500 IP address ranges or domains in each request.

        You must assign the uploaded assets to at least one attributed organization by using the `attributed_organizations` field. The `business_units` field is no longer supported on this endpoint.

        You must have **Instance Administrator** permissions to run this endpoint.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.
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

## Get Website Details

> Get details about specific websites based on website IDs. You can submit up to 20 website IDs. \
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

```yaml
paths:
  "/public_api/v1/assets/get_external_website":
    post:
      summary: Get Website Details
      description: "Get details about specific websites based on website IDs. You can submit up to 20 website IDs. \n\n**Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on."
      operationId: post-public_api-v1-assets-get_external_website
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
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: A dictionary containing the API request fields.
                  properties:
                    website_id_list:
                      type: array
                      description: "A list of website IDs representing the websites you want to get details for. \nLimit is 20 website IDs."
                      minItems: 1
                      maxItems: 20
                      items:
                        type: string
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
                      details:
                        type: array
                        items:
                          type: object
                          properties:
                            website_id:
                              type: string
                            host:
                              type: string
                            protocol:
                              type: string
                            is_active:
                              type: string
                            site_categories:
                              type: array
                              items:
                                type: string
                            technology_ids:
                              type: array
                              items:
                                type: string
                            first_observed:
                              type: integer
                            last_observed:
                              type: integer
                            provider_names:
                              type: array
                              items:
                                type: string
                            ips:
                              type: array
                              items:
                                type: string
                            port:
                              type: integer
                            active_service_ids:
                              type: array
                              items:
                                type: string
                            http_type:
                              type: string
                            security_assessments:
                              type: array
                              items:
                                type: object
                                properties:
                                  name:
                                    type: string
                                  priority:
                                    type: integer
                                  score:
                                    type: integer
                                  securityAssessmentDetails:
                                    type: object
                                    properties:
                                      pages:
                                        type: array
                                        items:
                                          type: object
                                          properties:
                                            url:
                                              type: string
                                            message:
                                              type: string
                                            elements:
                                              type: array
                                              items:
                                                type: object
                                                properties:
                                                  name:
                                                    type: string
                                                  value:
                                                    type: string
                                      description:
                                        type: string
                            rootPageHttpStatusCode:
                              type: string
                            isNonConfiguredHost:
                              type: boolean
                            externally_inferred_vulnerability_score:
                              type: integer
                            externally_inferred_cves:
                              type: array
                              items:
                                type: string
                            tags:
                              type: array
                              items:
                                type: string
                            assets:
                              type: array
                              items:
                                type: object
                                properties:
                                  id:
                                    type: string
                                  name:
                                    type: string
                                  assetType:
                                    type: string
                            technologies:
                              type: array
                              items:
                                type: object
                                properties:
                                  id:
                                    type: string
                                  version:
                                    type: string
                                  cpe:
                                    type: string
                                  categoryIds:
                                    type: array
                                    items:
                                      type: integer
                                  technologyDetails:
                                    type: object
                                    properties:
                                      confidence:
                                        type: integer
                                      urls:
                                        type: array
                                        items:
                                          type: object
                                          properties:
                                            url:
                                              type: string
                                            ip:
                                              type: string
                                            observed:
                                              type: integer
                                      evidence:
                                        type: object
                                        properties:
                                          impliedBy:
                                            type: array
                                            items:
                                              type: string
                                          patterns:
                                            type: array
                                            items:
                                              type: object
                                              properties:
                                                type:
                                                  type: string
                                                regex:
                                                  type: string
                                                value:
                                                  type: string
                                  name:
                                    type: string
                            third_party_resources:
                              type: array
                              items:
                                type: object
                                properties:
                                  url:
                                    type: string
                                  type:
                                    type: string
                                  thirdPartyResourceDetails:
                                    type: object
                                    properties:
                                      observed:
                                        type: integer
                            forms:
                              type: array
                              items:
                                type: object
                                properties:
                                  url:
                                    type: string
                                  action:
                                    type: string
                                  purpose:
                                    type: string
                                  formDetails:
                                    type: object
                                    properties:
                                      fields:
                                        type: array
                                        items:
                                          type: object
                                          properties:
                                            name:
                                              type: string
                                            maxLength:
                                              type: integer
                                            required:
                                              type: boolean
                                            dataType:
                                              type: string
                            details:
                              type: object
                              properties:
                                ips:
                                  type: array
                                  items:
                                    type: object
                                    properties:
                                      ip:
                                        type: string
                                      lastObserved:
                                        type: integer
                                      firstObserved:
                                        type: integer
                                screenshots:
                                  type: array
                                  items:
                                    type: object
                                    properties:
                                      url:
                                        type: string
                                      ip:
                                        type: string
                                      size:
                                        type: integer
                                      observed:
                                        type: integer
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

