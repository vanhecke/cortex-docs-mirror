# Models

Path: Cortex Cloud APIs > Cloud Infrastructure Entitlement Management (CIEM) > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-infrastructure-entitlement-management-ciem/models
Part: 2 of 3
## The ErrorResponse object

```yaml
components:
  schemas:
    ErrorResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
            err_msg:
              type: string
            err_extra:
              type: object
              properties:
                err_msg:
                  type: string
```

## The CustomLeastPrivilegedAccessResponseDto object

```yaml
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

## The RecommendationSnippetsDto object

```yaml
components:
  schemas:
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
```

## The LeastPrivilegedPermissionVerdict object

```yaml
components:
  schemas:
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

## The CiemAccessGetRequest object

```yaml
components:
  schemas:
    CiemAccessGetRequest:
      type: object
      description: Optional request body for CIEM access GET endpoints, supporting filtering and sorting.
      properties:
        filter:
          type: object
          description: Optional filters to apply to the results.
          properties:
            AND:
              type: array
              description: A list of filter conditions combined with AND logic.
              items:
                "$ref": "#/components/schemas/GetFilterObject"
        sort:
          type: array
          description: Optional sorting criteria for the results. The sort array is passed through as-is to the underlying Cortex Platform data endpoint.
          items:
            "$ref": "#/components/schemas/SortObject"
          minItems: 1
          maxItems: 1
    GetFilterObject:
      type: object
      description: Filter object for the CIEM access GET endpoints.
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      properties:
        SEARCH_FIELD:
          type: string
          description: Identifies the field to filter.
          enum:
          - access_levels
          - account_access_transformed
          - dest_cloud_account_id
          - dest_cloud_account_name
          - dest_cloud_region
          - dest_cloud_resource_id
          - dest_cloud_resource_name
          - dest_cloud_resource_type
          - dest_cloud_resource_uai
          - dest_cloud_service_name
          - destCategory
          - destination_access_labels
          - excessive_policies_count
          - grantedby_cloud_entity_id
          - grantedby_cloud_entity_name
          - grantedby_cloud_entity_type
          - grantedby_cloud_entity_uai
          - granterCategory
          - last_used
          - permission_scope
          - source_cloud_account_id
          - source_cloud_account_is_vendor
          - source_cloud_account_name
          - source_cloud_region
          - source_cloud_resource_id
          - source_cloud_resource_name
          - source_cloud_resource_type
          - source_cloud_resource_uai
          - source_cloud_service_name
          - sourceCategory
          - sourceVendorName
          - unused_actions_count
        SEARCH_TYPE:
          type: string
          description: |-
            Identifies the comparison operator you want to use for this filter. Valid values are:
            - `EQ`
          enum:
          - EQ
        SEARCH_VALUE:
          type: string
          description: Value that this filter must match.
    SortObject:
      type: object
      required:
      - field
      - order
      properties:
        field:
          type: string
          description: The field to sort by.
          enum:
          - account_access_transformed
          - dest_cloud_account_id
          - dest_cloud_account_name
          - dest_cloud_resource_id
          - dest_cloud_resource_name
          - dest_cloud_resource_type
          - dest_cloud_resource_uai
          - dest_cloud_service_name
          - excessive_policies_count
          - grantedby_cloud_entity_id
          - grantedby_cloud_entity_name
          - grantedby_cloud_entity_type
          - grantedby_cloud_entity_uai
          - is_last_access_supported
          - last_used
          - permission_scope
          - source_cloud_account_id
          - source_cloud_account_is_vendor
          - source_cloud_account_name
          - source_cloud_resource_id
          - source_cloud_resource_name
          - source_cloud_resource_type
          - source_cloud_resource_uai
          - source_cloud_service_name
          - unused_actions_count
        order:
          type: string
          description: The sort order.
          enum:
          - ASC
          - DESC
```

