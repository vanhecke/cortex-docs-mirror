# Code To Cloud Coverage

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Code To Cloud Coverage
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/code-to-cloud-coverage
Server: https://api-yourfqdn
API version: Cortex XSIAM 4.0
API for retrieving code-to-cloud coverage ratio for the requested view.

## Get Code-to-Cloud Coverage Ratio

> Returns the Code-to-Cloud coverage ratio, which measures the percentage of your assets that have a traceable lineage between code and cloud. This is the same value shown on the Code to Cloud dashboard.\
> \
> Set `direction` to choose which way lineage is traced, and `type` to choose which kind of asset to trace:\
> \
> | `direction` | Traces |\
> |---|---|\
> | `code_to_cloud` | Repositories → their deployed cloud assets |\
> | `cloud_to_code` | Cloud assets → their source repositories |\
> \
> | `type` | Traces |\
> |---|---|\
> | `artifact` | Repositories → the cloud images built from them |\
> | `infrastructure` | IaC resources → the cloud assets deployed from them |\
> \
> #### Required license\
> >\
> > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/code-to-cloud/coverage":
    get:
      operationId: GetCoverage
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/CoveragePublicApiResponse"
      description: |-
        Returns the Code-to-Cloud coverage ratio, which measures the percentage of your assets that have a traceable lineage between code and cloud. This is the same value shown on the Code to Cloud dashboard.

        Set `direction` to choose which way lineage is traced, and `type` to choose which kind of asset to trace:

        | `direction` | Traces |
        |---|---|
        | `code_to_cloud` | Repositories → their deployed cloud assets |
        | `cloud_to_code` | Cloud assets → their source repositories |

        | `type` | Traces |
        |---|---|
        | `artifact` | Repositories → the cloud images built from them |
        | `infrastructure` | IaC resources → the cloud assets deployed from them |

        #### Required license
        >
        > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
      tags:
      - Code to Cloud Coverage
      parameters:
      - in: query
        name: direction
        required: true
        schema:
          "$ref": "#/components/schemas/CodeToCloudDirection"
      - in: query
        name: type
        required: true
        schema:
          "$ref": "#/components/schemas/CodeToCloudDashboardType"
      - in: query
        name: only_onboarded
        required: false
        description: If `true`, only onboarded repositories are included in the calculation. Only applies when direction is `code_to_cloud` and type is `artifact`; ignored otherwise.
        schema:
          type: boolean
          default: false
      - in: query
        name: application
        required: false
        schema:
          type: string
        description: Limit the calculation to a single application, by name.
      - in: query
        name: provider
        required: false
        schema:
          type: string
        description: Limit the calculation to a single provider, by name .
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
      summary: Get Code-to-Cloud Coverage Ratio
components:
  schemas:
    CoveragePublicApiResponse:
      description: Returns the coverage ratio for the requested `direction` and `type`.
      type: object
      additionalProperties: false
      properties:
        coverage:
          type: number
          format: double
          description: The coverage ratio, as a decimal between `0` and `1`. Multiply by 100 to get the percentage shown on the Code to Cloud dashboard. Returns `0` if there isn't enough data to calculate coverage.
    CodeToCloudDirection:
      type: string
      description: The direction to trace lineage
      enum:
      - code_to_cloud
      - cloud_to_code
    CodeToCloudDashboardType:
      type: string
      description: The asset type to calculate coverage
      enum:
      - artifact
      - infrastructure
```
