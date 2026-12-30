# Outpost Management

Path: Cortex XSIAM APIs > Cloud Onboarding > Outpost Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-onboarding/outpost-management
Part: 3 of 3
## Get all or filtered outposts

> Get a list of all or filtered outposts.\
> \
> **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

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

        **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.
```
