# Attack Surface Management

Path: Cortex XSIAM APIs > Cortex Platform > Attack Surface Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/attack-surface-management
Part: 5 of 10
## Get Internet Exposure

> Get Internet exposure asset details according to the asset ID. You can send up to 20 IDs.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

```yaml
paths:
  "/public_api/v1/assets/get_asset_internet_exposure":
    post:
      tags:
      - Attack surface management
      summary: Get Internet Exposure
      description: |-
        Get Internet exposure asset details according to the asset ID. You can send up to 20 IDs.

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.
      operationId: post-public_api-v1-assets-get_asset_internet_exposure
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
                    asm_id_list:
                      type: array
                      description: Represents the asset ID for which you want to get the details.
                      items:
                        type: string
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                description: JSON object containing the query result.
                properties:
                  reply:
                    type: object
                    description: Asset details according to the asset ID.
                    properties:
                      details:
                        type: array
                        items:
                          type: object
                          properties:
                            asm_ids:
                              type: string
                            name:
                              type: string
                            type:
                              type: string
                            last_observed:
                              type: integer
                            first_observed:
                              type: integer
                            externally_detected_providers:
                              type: array
                              items:
                                type: string
                            created:
                              type: integer
                            ips:
                              type: array
                              items:
                                type: object
                            business_units:
                              type: array
                              items:
                                type: string
                            active_service_ids:
                              type: array
                              items:
                                type: object
                            all_service_ids:
                              type: array
                              items:
                                type: string
                            active_external_services_types:
                              type: array
                              items:
                                type: object
                            domain:
                              nullable: true
                            certificate_issuer:
                              nullable: true
                            certificate_algorithm:
                              nullable: true
                            certificate_classifications:
                              type: array
                              items:
                                type: object
                            resolves:
                              type: boolean
                            details:
                              type: object
                              properties:
                                providerDetails:
                                  type: array
                                  items:
                                    type: object
                                    properties:
                                      name:
                                        type: string
                                      displayName:
                                        type: string
                                domain:
                                  nullable: true
                                topLevelAssetMapperDomain:
                                  nullable: true
                                domainAssetType:
                                  nullable: true
                                isPaidLevelDomain:
                                  type: boolean
                                domainDetails:
                                  nullable: true
                                dnsZone:
                                  nullable: true
                                latestSampledIp:
                                  nullable: true
                                subdomainMetadata:
                                  nullable: true
                                recentIps:
                                  type: array
                                  items:
                                    type: object
                                businessUnits:
                                  type: array
                                  items:
                                    type: object
                                    properties:
                                      name:
                                        type: string
                                certificateDetails:
                                  nullable: true
                                inferredCvesObserved:
                                  type: array
                                  items:
                                    type: object
                                ip_ranges:
                                  type: object
                                  properties:
                                    "<ip_address>":
                                      type: object
                                      properties:
                                        IP_RANGE_ID:
                                          type: string
                                        FIRST_IP:
                                          type: string
                                        LAST_IP:
                                          type: string
                            external_services:
                              type: array
                              items:
                                type: object
                                properties:
                                  serviceType:
                                    type: string
                                  serviceKey:
                                    type: string
                                  activityStatus:
                                    type: string
                            externally_inferred_vulnerability_score:
                              nullable: true
                            externally_inferred_cves:
                              type: array
                              items:
                                type: object
```

## Get all External IP Address Ranges

> Get a list of all your Internet exposure filtered by business units and organization handles.\
> \
> The maximum result limit is 1000 ranges.\
> \
> Note: You can send a request to retrieve either **all** or **filtered** results.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

```yaml
paths:
  "/public_api/v1/assets/get_external_ip_address_ranges":
    post:
      summary: Get all External IP Address Ranges
      description: |-
        Get a list of all your Internet exposure filtered by business units and organization handles.

        The maximum result limit is 1000 ranges.

        Note: You can send a request to retrieve either **all** or **filtered** results.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.
      operationId: post-public_api-v1-assets-get_external_ip_address_ranges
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
                      description: Array of filter fields.
                      items:
                        type: object
                        properties:
                          field:
                            type: string
                            enum:
                            - business_units
                            - organization_handles
                            description: Identifies the external IP ranges field the filter is matching.
                          operator:
                            type: string
                            enum:
                            - contains
                            - not_contains
                            description: Identifies the comparison operator you want to use for this filter.
                          value:
                            type: string
                            description: Value that this filter must match.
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
                      default: 1000
                    sort:
                      type: object
                      description: Identifies the sort order for the result set.
                      properties:
                        field:
                          type: string
                          enum:
                          - Id
                          - first_ip
                          - last_ip
                          description: Identifies the field you want to sort by. Case-sensitive.
                          default: first_ip
                        keyword:
                          type: string
                          enum:
                          - ASC
                          - DESC
                          description: Whether you want to sort in ascending (`ASC`) or descending (`DESC`) order. Case-sensitive.
                          default: DESC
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
                          The total number of possible results, value is limited to 9,999.
                          Note: `total_count` value is limited. If the filter returns 10,000 results or more, the value will be 9,999, but you still can use paging until the data is finished.
                        maximum: 9999
                      result_count:
                        type: integer
                        description: The number of external IP ranges actually returned as result.
                      external_ip_address_ranges:
                        type: array
                        description: |-
                          A list of external IP address ranges (list).
                          Each IP address range is JSON.
                        items:
                          type: object
                          properties:
                            range_id:
                              type: string
                            first_ip:
                              type: string
                            last_ip:
                              type: string
                            ips_count:
                              type: integer
                            active_responsive_ips_count:
                              type: integer
                            date_added:
                              type: integer
                            business_units:
                              type: array
                              items:
                                type: string
                            organization_handles:
                              type: array
                              items:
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

