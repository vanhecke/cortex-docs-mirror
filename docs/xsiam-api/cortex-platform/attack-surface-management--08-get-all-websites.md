# Attack Surface Management

Path: Cortex XSIAM APIs > Cortex Platform > Attack Surface Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/attack-surface-management
Part: 8 of 10
## Get all Websites

> Get a complete or filtered list of your public-facing websites. \
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

```yaml
paths:
  "/public_api/v1/assets/get_external_websites":
    post:
      summary: Get all Websites
      description: "Get a complete or filtered list of your public-facing websites. \n\n**Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on."
      operationId: post-public_api-v1-assets-get_external_websites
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
        description: ''
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  type: object
                  description: A dictionary containing the API request fields. An empty dictionary returns all results.
                  properties:
                    filters:
                      type: array
                      description: Array of filter fields. Each JSON object must contain a field, operator, and value.
                      items:
                        type: object
                        properties:
                          field:
                            type: string
                            enum:
                            - ips
                            - technology_ids
                            - http_type
                            - is_active
                            - provider_names
                            - tags
                            - active_service_ids
                            - third_party_script_domains
                            - host
                            - authentication
                            - site_categories
                            - business_units_list
                            description: 'String that identifies the external service field the filter is matching. Filters are based on the following case-sensitive keywords:'
                          operator:
                            type: string
                            enum:
                            - in
                            - contains
                            - eq
                            - neq
                            - not_contains
                            description: |-
                              String that identifies the comparison operator you want to use for this filter. Valid operator keywords and corresponding filter fields are:

                              - **contains**/**not_contains** - used with `active_service_ids`, `authentication`, `host`, `provider_names`, `site_categories`, `technology_ids`, `third_party_script_domains`
                              - **eq**/**ne** - used with `ips`, `host`
                              - **in** - used with `is_active`, `http_type`, `tags`
                          value:
                            description: |-
                              Value that the filter must match. The contents of this field will differ depending on the website field that you specified for this filter:

                              - host - string
                              - is_active - values are `yes` or `no`
                              - technology_ids - list of strings
                              - provider_names - string
                              - site_categories - string
                              - active_service_ids - list of strings
                              - ips - list of strings
                              - tags - list of strings
                              - http_type - values are `http_only`, `http_redirects_to_https`, `https_only`
                              - third_party_script_domains - list of strings
                              - authentication - string
                              - business_units_list - list of business unit names
                            oneOf:
                            - type: string
                            - type: array
                              items: {}
                            - type: boolean
                    search_from:
                      type: integer
                      description: |-
                        An integer representing the start offset index of results
                        Default value: 0
                      minimum: 0
                      default: 0
                    search_to:
                      type: integer
                      description: |-
                        An integer representing the start offset index of results. Use this field to specify the number of results on a page when using page token pagination.
                        Default value: 500
                      minimum: 0
                      default: 500
                    sort:
                      type: object
                      description: Identifies the sort order for the result set. Values are case sensitive. The default sort is defined as `host` and `ASC`.
                      properties:
                        field:
                          type: string
                          enum:
                          - first_observed
                          - host
                          - last_observed
                          description: |-
                            Valid values are:
                            - `host`
                            - `first_observed`
                            - `last_observed`
                        keyword:
                          type: string
                          enum:
                          - ASC
                          - asc
                          - DESC
                          - desc
                          description: |-
                            Valid values are:

                            - `ASC` - ascending order
                            - `DESC` - descending order
                            `ASC` is the default.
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
                      result_count:
                        type: integer
                      websites:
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
                            third_party_script_domains:
                              type: array
                              items:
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
                            authentication:
                              type: array
                              items:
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
        '422':
          description: Unprocessable Entity
          content:
            application/json:
              schema:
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

## Get Websites Last Assessment

> Gets the time and status of the last update of websites data in Cortex. A status of "true" indicates the websites data update was successful.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

```yaml
paths:
  "/public_api/v1/assets/get_external_websites/last_external_assessment":
    post:
      tags:
      - Attack surface management
      summary: Get Websites Last Assessment
      description: |-
        Gets the time and status of the last update of websites data in Cortex. A status of "true" indicates the websites data update was successful.

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.
      operationId: post-public_api-v1-assets-get_external_websites-last_external_assessment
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
                  description: An empty dictionary returns the time and status of the last websites assessment.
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
                  last_external_assessment:
                    type: object
                    properties:
                      status:
                        type: boolean
                        description: |-
                          `True`: Updating website data succeeded.
                          `False`: Updating website data failed.
                      time:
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

