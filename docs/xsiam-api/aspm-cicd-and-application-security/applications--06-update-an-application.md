# Applications

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Applications
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/applications
Part: 6 of 9
## Update an application

> Updates the attributes of an existing application asset identified by its unique ID. Only the fields included in the request are updated; omitted fields or fields set to undefined remain unchanged.\
> \
> If the request does not include any updatable fields, the endpoint performs no update.\
> \
> > #### Required license:\
> >\
> > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/application/{applicationId}":
    put:
      operationId: UpdateApplication
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/CrudResponse"
      parameters:
      - in: path
        name: applicationId
        description: Unique ID of the Application
        required: true
        schema:
          type: string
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
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/UpdateApplicationRequest"
      summary: Update an application
      tags:
      - Applications
      description: |
        Updates the attributes of an existing application asset identified by its unique ID. Only the fields included in the request are updated; omitted fields or fields set to undefined remain unchanged.

        If the request does not include any updatable fields, the endpoint performs no update.

        > #### Required license:
        >
        > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
components:
  schemas:
    CrudResponse:
      type: object
      additionalProperties: false
      properties:
        status:
          type: boolean
          description: |-
            Displays the status of the application.

            `status: true` indicates that the update was successful. `status: false` indicates that the request was a no-op because no updatable fields were supplied.
          default: true
        applicationId:
          type: string
          description: Displays the Asset ID of the application.
        errorMessage:
          type: string
          description: Human-readable error detail. Present only when the operation did not succeed.
    UpdateApplicationRequest:
      type: object
      additionalProperties: false
      description: Body for updating an existing application. Every field is optional, only the fields present are modified (partial update); omitted fields are left unchanged.
      properties:
        businessCriticality:
          "$ref": "#/components/schemas/BusinessCriticality"
        businessUnit:
          type: string
          description: Business unit responsible for the asset.
        description:
          type: string
          description: Description providing additional details about the asset.
        compliance:
          type: array
          items:
            "$ref": "#/components/schemas/Compliance"
        businessOwner:
          type: array
          description: Business owners responsible for the asset. Specified as an array of user email addresses or team identifiers.
          items:
            type: string
        status:
          "$ref": "#/components/schemas/ApplicationStatus"
        type:
          type: array
          items:
            "$ref": "#/components/schemas/ApplicationType"
        deploymentType:
          type: array
          items:
            "$ref": "#/components/schemas/DeploymentType"
        dataClassification:
          "$ref": "#/components/schemas/DataClassification"
        applicationExposure:
          "$ref": "#/components/schemas/ApplicationExposure"
        vpEngOwners:
          type: array
          description: Vice President(s) of Engineering or other engineering leaders responsible for the application. Each value is a user email address or team identifier.
          items:
            type: string
        securityChampionOwners:
          type: array
          description: Security champion(s) responsible for the application. Each value is a user email address or team identifier.
          items:
            type: string
        devopsItOwners:
          type: array
          description: DevOps or IT owner(s) responsible for the application. Each value is a user email address or team identifier.
          items:
            type: string
        notificationLink:
          type: string
          description: External link to the application's notification channel, such as a Slack or Microsoft Teams channel.
        ticketingLink:
          type: string
          description: External ticketing or project management link for the application, such as a Jira project.
        tags:
          description: Free-form key/value labels. Max 7 tags. Replaces the tag set when provided.
          type: object
        observationTime:
          type: number
          format: double
          description: Ignored during updates. Accepted for backward compatibility and type validation, but not persisted.
        creationType:
          allOf:
          - "$ref": "#/components/schemas/CreationType"
          description: Ignored during updates. Accepted for backward compatibility, but not persisted. This field is immutable after creation.
        assetSelectionValues:
          allOf:
          - "$ref": "#/components/schemas/AssetSelectionValues"
          description: Resolved asset-selection values. Updating this field re-resolves the selection criteria and re-triggers the application workflow.
    BusinessCriticality:
      enum:
      - Critical
      - High
      - Medium
      - Low
      type: string
      description: The operational importance of the asset.
    Compliance:
      enum:
      - PCI-DSS
      - ISO 27001
      - SOX
      - NIST
      - GDPR
      - CCPA
      - HIPAA
      - FedRAMP
      type: string
      description: The compliance status or requirement category for an asset.
    ApplicationStatus:
      enum:
      - SUNSET
      - ACTIVE
      - DEMO
      - DORMANT
      - IN_DEVELOPMENT
      type: string
      description: "Custom defined lifecycle status of the application. Influences finding severity, policy enforcement, and SLA calculations. \n\n- `ACTIVE` is the default. \n- `SUNSET` indicates the application is being phased out (issues are more tolerated).\n- `DEMO` indicates a non-production demo instance. \n- `DORMANT` indicates the application is temporarily down. \n- `IN_DEVELOPMENT` indicates the application is not yet in production."
    ApplicationType:
      enum:
      - SAAS
      - MOBILE
      - AI
      - DESKTOP
      - OTHER
      type: string
      description: Application delivery type. Influences how issue urgency is calculated and how code-to-cloud mapping is performed. An application can have multiple types. `SAAS` is the default.
    DeploymentType:
      enum:
      - IAAS
      - K8S
      - PAAS
      - HYBRID
      - ON_PREMISES
      - N/A
      type: string
      description: Specifies how the application is deployed. An application can have multiple deployment types.
      title: Deployment Type
    DataClassification:
      enum:
      - CONFIDENTIAL
      - PUBLIC
      - HIGHLY_SENSITIVE
      - UNKNOWN
      type: string
      description: Specifies the application’s data classification.
      title: Data Classification
    ApplicationExposure:
      enum:
      - EXTERNAL
      - INTERNAL
      - UNKNOWN
      type: string
      description: |-
        Specifies whether the application can be accessed from the public internet or is restricted to internal environments:

        - `EXTERNAL`: The application (or any underlying runtime asset associated with it) is accessible from the public internet. It represents an internet-facing asset exposed to external traffic.
        - `INTERNAL`: The application is internal-only. It is deployed within private networks/VPCs and is not directly accessible from the public internet.
        - `UNKNOWN`: The default state. It indicates that network exposure has not been explicitly determined or configured, or that insufficient code-to-cloud/network telemetry exists to classify the exposure.
    CreationType:
      enum:
      - Auto
      - Manual
      - Import
      type: string
      description: "Defines how the application asset is created.\n* `Auto` — created automatically by a system-defined criteria.\n* `Manual` — created explicitly by a user or via the public API. \n* `Import` — created via CSV bulk import. This field is immutable after creation; it is accepted by the `PUT` schema for backward compatibility but is not persisted on update."
    AssetSelectionValues:
      anyOf:
      - items:
          type: string
        type: array
        description: Used for ORGANIZATION, REPOSITORY, ACCOUNT, VPC, and K8S_CLUSTER filter types. Each string is a URL or identifier value.
      - items:
          properties:
            value:
              type: string
            key:
              type: string
          required:
          - value
          - key
          type: object
        type: array
        description: Used for RESOURCE_TAG filter type. Each object is a `{key, value}` tag pair.
      - items:
          properties:
            namespace:
              type: string
            clusterId:
              type: string
          required:
          - namespace
          - clusterId
          type: object
        type: array
        description: Used for K8S_NAMESPACE filter type. Each object identifies a specific namespace within a cluster.
      description: 'The resolved asset-selection filter values for the application. The shape of this field depends on the filter type used in `assetSelection.filter.filterType`: `string[]` for ORGANIZATION, REPOSITORY, ACCOUNT, VPC, and K8S_CLUSTER; `{key, value}[]` for RESOURCE_TAG; `{clusterId, namespace}[]` for K8S_NAMESPACE.'
```

## Delete an application

> Deletes a specific application asset identified by its unique ID.\
> \
> > #### Required license:\
> >\
> > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/application/{applicationId}":
    delete:
      operationId: DeleteApplicationById
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                properties:
                  message:
                    type: string
                required:
                - message
                type: object
      parameters:
      - in: path
        name: applicationId
        description: Unique ID of the Application
        required: true
        schema:
          type: string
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
      summary: Delete an application
      tags:
      - Applications
      description: |-
        Deletes a specific application asset identified by its unique ID.

        > #### Required license:
        >
        > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
```

## List addable assets

> Returns assets that can be added to the specified application. Use this endpoint to find assets that are not currently associated with the application and manually add them to improve the application's asset inventory. Use the optional `filter` parameter to return specific subsets of assets, such as orphan assets, recently discovered assets, or assets with shared contributors. Results are paginated, with pages starting at `1`.\
> \
> > #### Required license:\
> >\
> > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/application/{applicationId}/assets/addable":
    get:
      operationId: GetAddableAssets
      summary: List addable assets
      description: |-
        Returns assets that can be added to the specified application. Use this endpoint to find assets that are not currently associated with the application and manually add them to improve the application's asset inventory. Use the optional `filter` parameter to return specific subsets of assets, such as orphan assets, recently discovered assets, or assets with shared contributors. Results are paginated, with pages starting at `1`.

        > #### Required license:
        >
        > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
      parameters:
      - in: path
        name: applicationId
        required: true
        description: The unique identifier of the application. Use the `id` field from the response of the Get applications endpoint. This value is the SHA-style identifier.
        schema:
          type: string
      - in: query
        name: page
        required: false
        description: The page number to return. Pages are numbered starting at 1. If you omit this parameter, the first page is returned.
        schema:
          format: double
          type: number
          default: 0
      - in: query
        name: pageSize
        required: false
        description: The number of assets to return on each page.
        schema:
          format: double
          type: number
          default: 100
          maximum: 500
      - in: query
        name: filter
        required: false
        description: |-
          A predefined filter that limits the assets returned. Supported values:
          - `RecentlyDiscovered`: Returns assets ingested into UAI within the last 7 days.
          - `OrphanAssets`: Returns assets that are not associated with any application.
          - `SameContributors`: Returns assets whose contributors overlap with contributors of assets already associated with the application.
        schema:
          "$ref": "#/components/schemas/AddableAssetFilter"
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
      responses:
        '200':
          description: A paginated list of the assets that you can add to the application.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetManageableAssetsResponse"
      tags:
      - Applications
components:
  schemas:
    AddableAssetFilter:
      type: string
      description: |-
        A predefined shortcut that filters the assets that are available to add.
        - `RecentlyDiscovered` - Returns assets that were discovered recently.
        - `OrphanAssets` - Returns assets that are not associated with any application.
        - `SameContributors` - Returns assets that share contributors with the application.
      enum:
      - RecentlyDiscovered
      - OrphanAssets
      - SameContributors
    GetManageableAssetsResponse:
      type: object
      description: A paginated list of assets that you can add to or remove from the application.
      additionalProperties: false
      properties:
        items:
          type: array
          description: The assets on the current page.
          items:
            "$ref": "#/components/schemas/ManageableAsset"
        currentPage:
          type: number
          format: double
          description: The number of the current page. Pages are numbered starting at 1.
        totalPages:
          type: number
          format: double
          description: The total number of pages that are available for the current page size.
        pageSize:
          type: number
          format: double
          description: The number of assets that are returned on each page.
        totalItems:
          type: number
          format: double
          description: The total number of assets that match the request.
    ManageableAsset:
      type: object
      description: An asset that you can add to or remove from the application.
      additionalProperties: false
      properties:
        assetId:
          type: string
          description: The unique identifier of the asset. Use this value in the `assetIds` field when you add or remove assets.
        assetName:
          type: string
          description: The display name of the asset, or `null` when the asset does not have a name.
        assetTypeCategory:
          type: string
          description: The category of the asset type, such as `Certificate` or `Repository`.
        assetTypeId:
          type: string
          description: The identifier of the asset type, such as `TLS_CERTIFICATE` or `GITHUB_REPOSITORY`.
        assetTypeClass:
          type: string
          description: The class of the asset type, such as `Identity`, `Code`, or `Compute`.
        assetProvider:
          type: string
          description: The provider that the asset belongs to, such as `AWS`, `GITHUB`, or `OTHER`.
        assetCloudRegion:
          type: string
          description: The cloud region where the asset is located, such as `us-east-1`. The value is empty or `null` when a region does not apply to the asset.
```

