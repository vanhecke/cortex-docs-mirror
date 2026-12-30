# Outpost Management

Path: Cortex Cloud APIs > Cloud Onboarding > Outpost Management
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/outpost-management
Part: 3 of 3
## Get all or filtered outposts

> Get a list of all or filtered outposts.\
> \
> **Required license:** Cortex Cloud Posture Management

```yaml
paths:
  "/public_api/v1/cloud_onboarding/get_outposts":
    post:
      summary: Get all or filtered outposts
      tags:
      - Outpost management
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
                      DATA:
                        type: array
                        items:
                          type: object
                          properties:
                            cloud_provider:
                              type: string
                            outpost_id:
                              type: string
                            created_at:
                              type: string
                            type:
                              type: string
                            cloud_partition:
                              type: string
                      FILTER_COUNT:
                        type: integer
                      TOTAL_COUNT:
                        type: integer
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      operationId: postGetOutposts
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
              properties:
                request_data:
                  type: object
                  properties:
                    filter_data:
                      type: object
                      properties:
                        sort:
                          type: array
                          items:
                            type: object
                            properties:
                              FIELD:
                                type: string
                              ORDER:
                                type: string
                        filter:
                          type: object
                          properties:
                            OR:
                              type: array
                              items:
                                type: object
                                properties:
                                  SEARCH_FIELD:
                                    type: string
                                  SEARCH_TYPE:
                                    type: string
                                  SEARCH_VALUE:
                                    type: string
                        paging:
                          type: object
                          properties:
                            from:
                              type: integer
                            to:
                              type: integer
      description: |-
        Get a list of all or filtered outposts.

        **Required license:** Cortex Cloud Posture Management
components:
  responses:
    ValidationError:
      description: Invalid Client Request Error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
    InternalServerError:
      description: Internal Server Error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
  schemas:
    BaseError:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: string
              description: Error code
            err_msg:
              type: string
              description: Error message
            err_extra:
              type: string
              description: Extra information about the error
```
