# Attack Surface Management

Path: Cortex XSIAM APIs > Cortex Platform > Attack Surface Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/attack-surface-management
Part: 4 of 10
## Get all Internet Exposures

> Get a list of all your Internet exposure filtered by business units, externally detected providers, externally inferred CVEs, mac addresses, names, IP addresses, whether it has an XDR agent, whether it has active external services, and type.\
> \
> The maximum result limit is 500 assets.\
> \
> Note: You can send a request to retrieve either all or filtered results.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

```yaml
paths:
  "/public_api/v1/assets/get_assets_internet_exposure":
    post:
      tags:
      - Attack surface management
      summary: Get all Internet Exposures
      description: |-
        Get a list of all your Internet exposure filtered by business units, externally detected providers, externally inferred CVEs, mac addresses, names, IP addresses, whether it has an XDR agent, whether it has active external services, and type.

        The maximum result limit is 500 assets.

        Note: You can send a request to retrieve either all or filtered results.

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.
      operationId: post-public_api-v1-assets-get_assets_internet_exposure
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
                            - business_units
                            - externally_detected_providers
                            - externally_inferred_cves
                            - mac_addresses
                            - name
                            - ip_address
                            - has_xdr_agent
                            - has_active_external_services
                            - type
                            description: Identifies the assets field the filter is matching.
                          operator:
                            type: string
                            enum:
                            - contains
                            - not_contains
                            - eq
                            - neq
                            - in
                            description: |-
                              Identifies the comparison operator you want to use for this filter. Valid keywords and values are:
                              `contains` / `not_contains`
                              - `business_units`, `externally_detected_providers`, `externally_inferred_cves`, `mac_address`, `name`: String
                              `eq` / `neq`
                              - `name`, `ip_address`: String
                              `in`
                              - `has_xdr_agent`: List of strings. Permitted values are: `yes`, `no`, `unknown`, `n/a`.
                              - `has_active_external_services`: List of strings. Permitted values are: `yes`, `no`, `unknown`.
                              - `type`: List of strings. Permitted values are: `certificate`, `cloud_compute_instance`, `on_prem`, `domain`, `unassociated_responsive_ip`.
                          value:
                            description: |-
                              Value that this filter must match. Valid keywords:
                              - `business_units`, `externally_detected_providers`, `externally_inferred_cves`, `mac_address`, `name`, `ip_address`: String
                              - `has_xdr_agent`: List of strings. Permitted values are: `yes`, `no`, `unknown`, `n/a`.
                              - `has_active_external_services`: List of strings. Permitted values are: `yes`, `no`, `unknown`.
                              - `type`: List of strings. Permitted values are: `certificate`, `cloud_compute_instance`, `on_prem`, `domain`, `unassociated_responsive_ip`.
                            oneOf:
                            - type: array
                              items:
                                type: string
                            - type: string
                        required:
                        - field
                        - operator
                        - value
                    search_from:
                      type: integer
                      description: Represents the start offset index of results.
                      default: 0
                    search_to:
                      type: integer
                      description: Represents the end offset index of results.
                      default: 500
                    sort:
                      type: object
                      description: Identifies the sort order for the result set.
                      properties:
                        field:
                          type: string
                          enum:
                          - name
                          - first_observed
                          - last_observed
                          description: The field you want to sort by. Case-sensitive.
                          default: name
                        keyword:
                          type: string
                          enum:
                          - ASC
                          - DESC
                          description: Whether you want to sort in ascending or descending order.
                          default: ASC
                      required:
                      - field
                      - keyword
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
                      total_count:
                        type: integer
                        description: |-
                          Total number of possible results.
                          Note: The `total_count` value is limited to 9,999. If the filter returns 10,000 results or more, the value will be 9,999, but you can still use paging until the data finishes.
                        maximum: 9999
                      result_count:
                        type: integer
                        description: The number of Internet exposure assets actually returned as results.
                      assets_internet_exposure:
                        type: array
                        description: A list of Internet exposure assets.
                        items:
                          type: object
                          properties:
                            asm_ids:
                              type: array
                              items:
                                type: string
                            name:
                              type: string
                            asset_type:
                              type: string
                            cloud_provider:
                              nullable: true
                            externally_detected_providers:
                              type: array
                              items:
                                type: string
                            region:
                              nullable: true
                            ips:
                              type: array
                              items:
                                type: object
                            business_units:
                              type: array
                              items:
                                type: string
                            management_status:
                              type: array
                              items:
                                type: object
                            iot_model:
                              nullable: true
                            iot_category:
                              nullable: true
                            iot_profile:
                              nullable: true
                            sensor:
                              type: array
                              items:
                                type: string
                            service_type:
                              type: array
                              items:
                                type: object
                            last_observed:
                              type: integer
                            first_observed:
                              type: integer
                            has_active_externally_services:
                              type: boolean
                            has_xdr_agent:
                              type: string
                            certificate_classifications:
                              type: array
                              items:
                                type: object
                            certificate_issuer:
                              nullable: true
                            certificate_algorithm:
                              nullable: true
                            mac_addresses:
                              type: array
                              items:
                                type: object
                            cloud_id:
                              nullable: true
                            ip_ranges:
                              type: array
                              items:
                                type: object
                            domain_resolves:
                              type: boolean
                            operation_system:
                              nullable: true
                            asm_va_score:
                              nullable: true
                            externally_inferred_cves:
                              type: array
                              items:
                                type: object
                            agent_id:
                              nullable: true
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

