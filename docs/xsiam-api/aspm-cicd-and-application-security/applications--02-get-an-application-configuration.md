# Applications

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Applications
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/applications
Part: 2 of 9
## Get an application configuration

> Retrieves the application configuration settings.\
> \
> > #### Required license:\
> >\
> > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/application/configuration":
    get:
      operationId: GetApplicationSettingsConfiguration
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ApplicationConfigurationSettings"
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
      summary: Get an application configuration
      tags:
      - Applications
      description: |-
        Retrieves the application configuration settings.

        > #### Required license:
        >
        > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
components:
  schemas:
    ApplicationConfigurationSettings:
      type: object
      properties:
        keepApplicationRefresh:
          type: boolean
          description: Indicates if the system is configured to automatically and periodically refresh the application's metadata and asset data.
        areSbomIssuesConsideredNew:
          type: boolean
          description: Indicates if findings from Software Bill of Materials (SBOM) scans are treated as brand-new issues for tracking and compliance purposes.
        sla:
          type: object
          description: Contains the Service Level Agreement (SLA) configurations, defining the resolution timeframes for various severity levels.
          properties:
            CRITICAL:
              type: object
              description: Defines the SLA target days for issues classified as CRITICAL severity.
              properties:
                targetDays:
                  type: integer
                  description: The number of calendar days set as the target for resolving issues of this specific severity level. A value of **0** indicates the SLA is waived or not enforced.
            HIGH:
              type: object
              description: Defines the SLA target days for issues classified as HIGH severity.
              properties:
                targetDays:
                  type: integer
                  description: The number of calendar days set as the target for resolving issues of this specific severity level. A value of **0** indicates the SLA is waived or not enforced.
            MEDIUM:
              type: object
              description: Defines the SLA target days for issues classified as MEDIUM severity.
              properties:
                targetDays:
                  type: integer
                  description: The number of calendar days set as the target for resolving issues of this specific severity level. A value of **0** indicates the SLA is waived or not enforced.
            LOW:
              type: object
              description: Defines the SLA target days for issues classified as LOW severity.
              properties:
                targetDays:
                  type: integer
                  description: The number of calendar days set as the target for resolving issues of this specific severity level. A value of **0** indicates the SLA is waived or not enforced.
            approaching:
              type: object
              description: Defines the early warning threshold that triggers notifications before an SLA is officially breached.
              properties:
                targetDays:
                  type: integer
                  description: The number of calendar days set as the target for defining the 'approaching' window.
```

