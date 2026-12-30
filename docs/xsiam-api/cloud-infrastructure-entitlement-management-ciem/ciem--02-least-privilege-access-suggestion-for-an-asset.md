# CIEM

Path: Cortex XSIAM APIs > Cloud Infrastructure Entitlement Management (CIEM) > CIEM
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-infrastructure-entitlement-management-ciem/ciem
Part: 2 of 5
## Least Privilege Access suggestion for an asset

> Returns least privilege access (LPA) recommendations based on the asset's existing IAM policies or roles. The recommendations preserve all actions performed by the asset during the specified lookback period while minimizing the number of existing policies or roles required. \
> \
> Use this endpoint to apply the returned configuration snippets to remediate over-privileged identities.\
> \
> **Required license:** Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM license that has the Cloud Posture Security or Cloud Runtime Security add-on.

```yaml
security: []
paths:
  "/public_api/ciem/v1/assets/{assetId}/least-privileged-access":
    get:
      operationId: custom-least-privilege-access-by-uai
      summary: Least Privilege Access suggestion for an asset
      description: "Returns least privilege access (LPA) recommendations based on the asset's existing IAM policies or roles. The recommendations preserve all actions performed by the asset during the specified lookback period while minimizing the number of existing policies or roles required. \n\nUse this endpoint to apply the returned configuration snippets to remediate over-privileged identities.\n\n**Required license:** Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM license that has the Cloud Posture Security or Cloud Runtime Security add-on."
      tags:
      - CIEM
      parameters:
      - name: assetId
        in: path
        description: Unique identifier of the asset.
        required: true
        schema:
          type: string
      - name: output_format
        in: query
        description: |-
          Format of the remediation configuration snippets returned in `recommendationSnippets`. Supported values depend on the selected `cloud_type`:
          - `JSON` — Supported for AWS, Azure, and GCP
          - `TERRAFORM` — Supported for AWS, Azure, and GCP
          - `CF` — Supported only for AWS (CloudFormation)
          - `CLI` — Supported only for GCP
          - `ALL` — Returns all supported formats available for the asset's cloud provider (AWS, Azure, or GCP)
        required: true
        schema:
          type: string
          enum:
          - JSON
          - TERRAFORM
          - CF
          - CLI
          - ALL
      - name: lookback_duration_days
        in: query
        description: Number of days to look back when evaluating actions performed by the asset. Only actions observed during this lookback period are used to generate the least-privilege configuration.
        schema:
          type: integer
          minimum: 1
          maximum: 365
        required: true
      - name: cloud_type
        in: query
        description: Cloud service provider associated with the asset. This value must match the asset's actual cloud provider. The supported `output_format` values depend on the selected cloud provider.
        required: true
        schema:
          type: string
          enum:
          - AWS
          - AZURE
          - GCP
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
      responses:
        '200':
          description: OK. Indicates that the Least Privilege Access suggestion generated successfully.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/CustomLeastPrivilegedAccessResponseDto"
        '400':
          description: Bad Request — The request is malformed or contains invalid parameter values.
        '401':
          description: Unauthorized — The `Authorization` header is missing or contains an invalid API key.
        '500':
          description: Internal Server Error — The server encountered an unexpected error. This may occur if the specified `assetId` does not exist, or if the `output_format` and `cloud_type` combination is not supported for the asset's cloud provider.
components:
  schemas:
    CustomLeastPrivilegedAccessResponseDto:
      type: object
      description: Response containing the generated Least Privilege Access configuration for the asset.
      properties:
        recommendationSnippets:
          "$ref": "#/components/schemas/RecommendationSnippetsDto"
        verdicts:
          type: array
          description: List of permission verdicts for each action associated with the asset. Each verdict indicates whether the action should be kept or removed based on usage during the lookback period.
          items:
            "$ref": "#/components/schemas/LeastPrivilegedPermissionVerdict"
        recommendedActionType:
          type: string
          description: |-
            The recommended remediation action based on the evaluation of the asset's permissions.
            - `applySnippets` — The asset has excess permissions. Apply the configuration snippets in `recommendationSnippets` to enforce least-privilege access.
            - `removeAllPolicies` — No actions were observed during the lookback period. Remove all policies or roles currently assigned to the asset.
            - `noActionRequired` — The asset's current permissions already satisfy least-privilege requirements. No remediation is needed.
            - `manuallyRemoveUnusedActions` — The asset has unused permissions that cannot be automatically remediated using configuration snippets. Review and remove the unused permissions manually.
          enum:
          - applySnippets
          - removeAllPolicies
          - noActionRequired
          - manuallyRemoveUnusedActions
    RecommendationSnippetsDto:
      type: object
      description: Remediation configuration snippets for applying the recommended least-privilege permissions. Depending on the requested `output_format`, one or more fields are populated.
      properties:
        json:
          type: array
          description: Remediation snippets in JSON format. Returned when `output_format=JSON` or `output_format=ALL`. Supported for AWS, Azure, and GCP.
          items:
            type: string
            description: A serialized JSON string representing a single cloud API call. Parse this string as JSON to access the `url` and `body` fields.
        terraform:
          type: array
          description: Remediation snippets in Terraform format. Returned when `output_format=TERRAFORM` or `output_format=ALL`. Supported for AWS, Azure, and GCP.
          items:
            type: string
            description: A Terraform HCL resource block string defining the least-privilege role or policy.
        cloudFormation:
          type: array
          description: Remediation snippets in AWS CloudFormation format. Returned when `output_format=CF` or `output_format=ALL`. Supported for AWS only.
          items:
            type: string
            description: An AWS CloudFormation template fragment string defining the least-privilege IAM policy or role.
        cli:
          type: array
          description: Remediation snippets as Google Cloud CLI (gcloud) commands. Returned when `output_format=CLI` or `output_format=ALL`. Supported for GCP only.
          items:
            type: string
    LeastPrivilegedPermissionVerdict:
      type: object
      description: List of permission verdicts for actions associated with the asset. Each verdict indicates whether an action should be retained or removed based on its usage during the specified lookback period.
      properties:
        actionName:
          type: string
          description: The cloud permission action that was evaluated. The format varies by cloud provider (for example, `s3:PutObject` for AWS, `Microsoft.Compute/disks/write` for Azure, or `compute.instances.get` for GCP).
        policyName:
          type: string
          description: Name of the policy or role that grants the evaluated action.
        recommendation:
          type: string
          description: |-
            Recommended action for the evaluated permission.
            - `Keep` — The action was used during the lookback period and should be retained.
            - `Remove` — The action was not used during the lookback period and should be removed to enforce least privilege.
          enum:
          - Keep
          - Remove
        source:
          type: string
          description: |-
            Source of the access data used to determine the recommendation.
            - `CIEM_LAST_ACCESS` — Based on last-access activity collected by CIEM.
            - `ACCESS_ADVISOR` — Based on access advisor data provided by the cloud provider (for example, AWS IAM Access Advisor), which reports the last time a service was accessed.
          enum:
          - CIEM_LAST_ACCESS
          - ACCESS_ADVISOR
```

