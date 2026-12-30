# Integrations

Path: Cortex XSIAM APIs > Integrations
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/integrations/integrations
Part: 2 of 5
## Get all integrations

```yaml
paths:
  "/xsoar/public/v1/settings/integration-commands":
    get:
      summary: Get all integrations
      tags:
      - Integrations
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: string
                    name:
                      type: string
                    display:
                      type: string
                    category:
                      type: string
                    description:
                      type: string
                    detailedDescription:
                      type: string
                    feed:
                      type: boolean
                    commands:
                      type: array
                      items:
                        type: object
                        properties:
                          name:
                            type: string
                          deprecated:
                            type: boolean
                          arguments:
                            type: array
                            items:
                              type: object
                              properties:
                                name:
                                  type: string
                                required:
                                  type: boolean
                                deprecated:
                                  type: boolean
                                hidden:
                                  type: boolean
                                default:
                                  type: boolean
                                secret:
                                  type: boolean
                                description:
                                  type: string
                                defaultValue:
                                  type: string
                                type:
                                  type: string
                          outputs:
                            type: object
                            nullable: true
                          important:
                            type: object
                            nullable: true
                          description:
                            type: string
                          execution:
                            type: boolean
                          cartesian:
                            type: boolean
                          hidden:
                            type: boolean
                          docsHidden:
                            type: boolean
                          sensitive:
                            type: boolean
                          timeout:
                            type: integer
                          permitted:
                            type: boolean
                          indicatorAction:
                            type: boolean
                          definitionId:
                            type: string
                          gomAction:
                            type: boolean
                          polling:
                            type: boolean
      operationId: get-xsoar-settings-integration-commands
      description: Get all integrations.
      parameters:
      - name: Authorization
        in: header
        required: true
        description: api_key
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        required: true
        description: api_key_id
        schema:
          type: string
```

## Delete an integration instance by its ID

```yaml
paths:
  "/xsoar/public/v1/settings/integration/{instance_id}":
    delete:
      summary: Delete an integration instance by its ID
      tags:
      - Integrations
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties: {}
      operationId: delete-settings-integration-id
      parameters:
      - name: Authorization
        in: header
        required: true
        description: api_key
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        required: true
        description: api_key_id
        schema:
          type: string
      description: Delete an integration instance identified by its ID.
```

## Get details on integration instances, engines, and health

> Get details on all of the integrations, integration instances, engines, and health.> \
>> \
> The response is likely to be very large.

