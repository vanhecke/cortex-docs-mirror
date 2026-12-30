# Applications

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Applications
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/applications
Part: 7 of 9
## List removable assets

> Returns assets that can be removed from the specified application. Use this endpoint to identify assets that are currently associated with the application and are eligible for manual removal. Results are paginated, with pages starting at `1`.\
> \
> > #### Required license:\
> >\
> > Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

```yaml
security: []
paths:
  "/public_api/appsec/v1/application/{applicationId}/assets/removable":
    get:
      operationId: GetRemovableAssets
      summary: List removable assets
      description: |-
        Returns assets that can be removed from the specified application. Use this endpoint to identify assets that are currently associated with the application and are eligible for manual removal. Results are paginated, with pages starting at `1`.

        > #### Required license:
        >
        > Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.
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
          maximum: 500
          default: 100
      - schema:
          type: string
        in: header
        required: true
        name: Authorization
        description: "{api_key}"
      - schema:
          type: string
        in: header
        required: true
        name: x-xdr-auth-id
        description: "{api_key_id}"
      responses:
        '200':
          description: A paginated list of the assets that you can remove from the application.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetManageableAssetsResponse"
      tags:
      - Applications
components:
  schemas:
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

## Add or remove assets

> Adds or removes assets from the specified application. Set the `operation` field to `ADD` to associate the specified assets with the application, or to `REMOVE` to disassociate them. Each request creates a single override action and returns an `actionId` that identifies the operation and all affected assets. You can use this `actionId` to undo the operation with **Revert asset override action**.\
> \
> To identify assets that can be added, use **List addable assets**. To identify assets that can be removed, use **List removable assets**.\
> \
> > #### Required license:\
> >\
> > Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

```yaml
security: []
paths:
  "/public_api/appsec/v1/application/{applicationId}/assets/override":
    post:
      operationId: OverrideAssets
      summary: Add or remove assets
      description: |-
        Adds or removes assets from the specified application. Set the `operation` field to `ADD` to associate the specified assets with the application, or to `REMOVE` to disassociate them. Each request creates a single override action and returns an `actionId` that identifies the operation and all affected assets. You can use this `actionId` to undo the operation with **Revert asset override action**.

        To identify assets that can be added, use **List addable assets**. To identify assets that can be removed, use **List removable assets**.

        > #### Required license:
        >
        > Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.
      parameters:
      - in: path
        name: applicationId
        required: true
        description: The unique identifier of the application. Use the `id` field from the response of the Get applications endpoint. This value is the SHA-style identifier.
        schema:
          type: string
      - schema:
          type: string
        in: header
        required: true
        name: Authorization
        description: "{api_key}"
      - schema:
          type: string
        in: header
        required: true
        name: x-xdr-auth-id
        description: "{api_key_id}"
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/OverrideAssetsRequest"
      responses:
        '200':
          description: The override action completed. The response includes the action identifier and the assets that were processed.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/OverrideAssetsResponse"
        '404':
          description: The specified application was not found. This endpoint validates the `applicationId` and returns this error when no matching application exists.
          content:
            application/json:
              schema:
                type: object
                properties:
                  errorCode:
                    type: string
                    description: Error code or message
                  message:
                    type: string
                    description: Detailed error message with resolution.
        '422':
          description: The request failed validation. For example, the `operation` field is missing, the `operation` value is not one of `ADD` or `REMOVE`, or `assetIds` is empty.
          content:
            application/json:
              schema:
                type: object
                properties:
                  value:
                    type: object
                    properties:
                      errorCode:
                        type: string
                        description: Error code
                      message:
                        type: string
                        description: Error message
                      details:
                        type: object
                        description: Error details
                        properties:
                          body.operation:
                            type: object
                            properties:
                              message:
                                type: string
                              value:
                                type: string
      tags:
      - Applications
components:
  schemas:
    OverrideAssetsRequest:
      type: object
      description: The assets to add or remove and the operation to apply.
      properties:
        assetIds:
          type: array
          description: The unique identifiers of the assets to add or remove. To find assets that you can add, use List addable assets. To find assets that you can remove, use List removable assets.
          items:
            type: string
        operation:
          "$ref": "#/components/schemas/OperationType"
        filter:
          type: string
          description: An optional filter expression that is stored with the override action, such as `assetProvider=AWS`. The `assetIds` field is always required, even when you provide a filter. The filter is recorded with the action and is returned in the `filter` field of List override actions.
      required:
      - assetIds
      - operation
      additionalProperties: false
    OperationType:
      type: string
      description: |-
        The type of override operation to apply to the specified assets.
        - `ADD` - Adds the assets to the application.
        - `REMOVE` - Removes the assets from the application.
      enum:
      - ADD
      - REMOVE
    OverrideAssetsResponse:
      type: object
      description: The result of an add or remove override operation.
      additionalProperties: false
      properties:
        success:
          type: boolean
          description: Indicates whether the override operation completed successfully.
        actionId:
          type: string
          description: The unique identifier of the override action. Use this value to revert the action with Revert overrides by action ID.
        processed:
          type: array
          description: The unique identifiers of the assets that the operation processed successfully.
          items:
            type: string
        failed:
          type: array
          description: The assets that the operation failed to process, together with the reason for each failure.
          items:
            type: object
            properties:
              reason:
                type: string
                description: The reason that the asset failed to process.
              assetId:
                type: string
                description: The unique identifier of the asset that failed to process.
```

## List override actions

> Returns the history of manual asset override actions for the specified application. Each entry represents a single add or remove action and includes the affected assets, the operation, the user who performed it, and the timestamp when it was created. Results are paginated, with pages starting at 1.\
> \
> > #### Required license:\
> >\
> > Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

```yaml
security: []
paths:
  "/public_api/appsec/v1/application/{applicationId}/assets/overrides":
    get:
      operationId: GetOverrides
      summary: List override actions
      description: |-
        Returns the history of manual asset override actions for the specified application. Each entry represents a single add or remove action and includes the affected assets, the operation, the user who performed it, and the timestamp when it was created. Results are paginated, with pages starting at 1.

        > #### Required license:
        >
        > Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.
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
        description: The number of override actions to return on each page.
        schema:
          format: double
          type: number
          default: 100
          maximum: 500
      - schema:
          type: string
        in: header
        name: Authorization
        required: true
        description: "{api_key}"
      - schema:
          type: string
        in: header
        required: true
        name: x-xdr-auth-id
        description: "{api_key_id}"
      responses:
        '200':
          description: A paginated list of the override actions that were applied to the application.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/BasicPaginatedResponse_ApplicationAssetOverrideResponse-Array_"
      tags:
      - Applications
components:
  schemas:
    BasicPaginatedResponse_ApplicationAssetOverrideResponse-Array_:
      type: object
      description: A paginated list of override actions that were applied to the application.
      additionalProperties: false
      properties:
        data:
          type: array
          description: The override actions on the current page.
          items:
            "$ref": "#/components/schemas/ApplicationAssetOverrideResponse"
        hasNext:
          type: boolean
          description: Indicates whether more pages of results are available. When the value is `true`, request the next page to retrieve additional results.
    ApplicationAssetOverrideResponse:
      type: object
      description: A single override action that was applied to the application.
      additionalProperties: false
      properties:
        actionId:
          type: string
          description: The unique identifier of the override action. Use this value to revert the action with Revert overrides by action ID.
        assetIds:
          type: array
          description: The unique identifiers of the assets that the override action affected.
          items:
            type: string
        operationType:
          "$ref": "#/components/schemas/OperationType"
        userEmail:
          type: string
          description: The email address of the user who performed the override action. When an API token performs the action, this value identifies the token.
        filter:
          type: string
          description: The filter expression that was used to select the assets, or `null` if the action did not use a filter.
          nullable: true
        createdAt:
          type: string
          description: The date and time when the override action was created, in ISO 8601 format.
    OperationType:
      type: string
      description: |-
        The type of override operation to apply to the specified assets.
        - `ADD` - Adds the assets to the application.
        - `REMOVE` - Removes the assets from the application.
      enum:
      - ADD
      - REMOVE
```

## Revert asset override action

> Reverts a manual asset override action by its `actionId`. Reverting an action undoes the add or remove operation for all assets affected by that override action. To find the `actionId`, use the value returned by **Add or remove assets** or the `actionId` value from **List override actions**.\
> \
> > #### Required license:\
> >\
> > Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

```yaml
security: []
paths:
  "/public_api/appsec/v1/application/{applicationId}/assets/overrides/{actionId}":
    delete:
      operationId: RevertOverrides
      summary: Revert asset override action
      description: |-
        Reverts a manual asset override action by its `actionId`. Reverting an action undoes the add or remove operation for all assets affected by that override action. To find the `actionId`, use the value returned by **Add or remove assets** or the `actionId` value from **List override actions**.

        > #### Required license:
        >
        > Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.
      parameters:
      - in: path
        name: applicationId
        required: true
        description: The unique identifier of the application. Use the `id` field from the response of the Get applications endpoint. This value is the SHA-style identifier.
        schema:
          type: string
      - in: path
        name: actionId
        required: true
        description: The unique identifier of the override action to revert. Retrieve this value from the `actionId` field in the response of Add or remove assets or List override actions.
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
      responses:
        '200':
          description: The override action was reverted. The response lists the assets whose override was undone.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/RevertOverridesResponse"
        '404':
          description: The resource was not found. This endpoint returns this error when the specified application does not exist, or when no override action matches the specified action identifier in the application.
          content:
            application/json:
              schema:
                type: object
                properties:
                  errorCode:
                    type: string
                    description: Error code or message
                  message:
                    type: string
                    description: Detailed error message.
      tags:
      - Applications
components:
  schemas:
    RevertOverridesResponse:
      type: object
      description: The result of a revert operation.
      additionalProperties: false
      properties:
        success:
          type: boolean
          description: Indicates whether the revert operation completed successfully.
        reverted:
          type: array
          description: The unique identifiers of the assets whose override was reverted.
          items:
            type: string
```

