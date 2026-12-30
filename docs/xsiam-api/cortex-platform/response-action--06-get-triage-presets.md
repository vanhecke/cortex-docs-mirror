# Response Action

Path: Cortex XSIAM APIs > Cortex Platform > Response Action
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/response-action
Part: 6 of 6
## Get triage presets

> Get all triage preset information including triage name, platform, description, created by, and triage type.> \
>> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Forensics add-on.

```yaml
paths:
  "/public_api/v1/get_triage_presets":
    post:
      tags:
      - Response Action
      summary: Get triage presets
      description: "Get all triage preset information including triage name, platform, description, created by, and triage type.\r\n\r\n**Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Forensics add-on."
      operationId: post-public_api-v1-get_triage_presets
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
                      triage_presets:
                        type: array
                        items:
                          type: object
                          properties:
                            uuid:
                              type: string
                              description: Preset/configuration UUID
                            name:
                              type: string
                              description: Triage name
                            os:
                              type: string
                              description: 'Triage operating system/platform: `Windows` or `macOS`'
                            description:
                              type: string
                              description: Description
                            created_by:
                              type: string
                              description: Triage was created by
                            type:
                              type: string
                              description: 'Triage type: Online, Offline, Online/Offline'
```
