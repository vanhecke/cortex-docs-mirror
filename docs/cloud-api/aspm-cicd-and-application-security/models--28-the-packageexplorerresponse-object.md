# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 28 of 31
## The PackageExplorerResponse object

```yaml
components:
  schemas:
    PackageExplorerResponse:
      type: object
      additionalProperties: false
      properties:
        name:
          type: string
          description: Name of the package as it appears in the package manager registry.
        version:
          type: string
          description: The version of the package.
        package_type:
          allOf:
          - "$ref": "#/components/schemas/PackageType"
          nullable: true
        ecosystem:
          type: string
          description: The package manager ecosystem where this package is used (for example, NPM, YARN, MAVEN, or GRADLE). Each result represents an ecosystem where the package version was detected.
          nullable: true
        operational_risk:
          type: string
          description: The assessed operational risk level of the package version (for example, LOW, MEDIUM, or HIGH). Returns `null` if no assessment is available.
          nullable: true
        used_in:
          allOf:
          - "$ref": "#/components/schemas/UsedInCounts"
          nullable: true
          description: Usage counts showing where this package version is used, including code repositories, runtime environments, and deployed artifacts within the ecosystem.
        vulnerabilities:
          allOf:
          - "$ref": "#/components/schemas/VulnerabilityCounts"
          nullable: true
          description: 'Number of known vulnerabilities for this package version by severity level.

            '
    PackageType:
      type: string
      enum:
      - OSS
      - OS
      description: Type of the package. OSS indicates an open-source software package; OS indicates an operating system package.
    UsedInCounts:
      type: object
      additionalProperties: false
      properties:
        code:
          type: number
          format: double
          description: Number of code repositories that include this package.
          nullable: true
        runtime:
          type: number
          format: double
          description: Number of runtime environments where this package is detected.
          nullable: true
        deploy:
          type: number
          format: double
          description: Number of deployed artifacts or images that include this package.
          nullable: true
    VulnerabilityCounts:
      type: object
      additionalProperties: false
      properties:
        critical:
          type: number
          format: double
          description: Number of critical-severity vulnerabilities associated with this package version.
          nullable: true
        high:
          type: number
          format: double
          description: Number of high-severity vulnerabilities associated with this package version.
          nullable: true
        medium:
          type: number
          format: double
          description: Number of medium-severity vulnerabilities associated with this package version.
          nullable: true
        low:
          type: number
          format: double
          description: Number of low-severity vulnerabilities associated with this package version.
          nullable: true
        info:
          type: number
          format: double
          description: Number of informational vulnerabilities associated with this package version.
          nullable: true
```

## The CoveragePublicApiResponse object

```yaml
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
```

## The CodeToCloudDirection object

```yaml
components:
  schemas:
    CodeToCloudDirection:
      type: string
      description: The direction to trace lineage
      enum:
      - code_to_cloud
      - cloud_to_code
```

## The CodeToCloudDashboardType object

```yaml
components:
  schemas:
    CodeToCloudDashboardType:
      type: string
      description: The asset type to calculate coverage
      enum:
      - artifact
      - infrastructure
```

## The OperationType object

```yaml
components:
  schemas:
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

## The OverrideAssetsRequest object

```yaml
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
```

## The OverrideAssetsResponse object

```yaml
components:
  schemas:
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

## The ApplicationAssetOverrideResponse object

```yaml
components:
  schemas:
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

## The BasicPaginatedResponse_ApplicationAssetOverrideResponse-Array_ object

```yaml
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

## The RevertOverridesResponse object

```yaml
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

## The ManageableAsset object

```yaml
components:
  schemas:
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

## The GetManageableAssetsResponse object

```yaml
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

## The AddableAssetFilter object

```yaml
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
```

## The AttestationRotation object

```yaml
components:
  schemas:
    AttestationRotation:
      description: Key rotation settings.
      properties:
        policyDays:
          type: number
          format: double
          description: Rotation period, in days.
        nextRotationTS:
          type: number
          format: double
          description: Time when the key is next due for rotation, in epoch milliseconds. The server computes this value from `policyDays`.
      required:
      - policyDays
      - nextRotationTS
      type: object
      additionalProperties: false
```

## The AttestationKeyStatus object

```yaml
components:
  schemas:
    AttestationKeyStatus:
      description: |-
        Status of the key. The status is derived at read time and is never stored.
        - `active`: The key is healthy.
        - `rotation-due`: The key is within 7 days of `nextRotationTS`.
        - `expired`: The key is past `nextRotationTS`.
        - `deleted`: The key is soft-deleted. This value takes precedence over the rotation-based values.
      enum:
      - active
      - rotation-due
      - expired
      - deleted
      type: string
```

## The PublicKeyMetadata object

```yaml
components:
  schemas:
    PublicKeyMetadata:
      description: Metadata for a public key. This object never contains key material.
      properties:
        keyName:
          type: string
          description: Name the key is registered under.
        publicKeyFingerprint:
          type: string
          description: Fingerprint of the key in `SHA256:<base64>` format. The backend derives the fingerprint from the DER-encoded SubjectPublicKeyInfo (SPKI).
        rotation:
          "$ref": "#/components/schemas/AttestationRotation"
        keyStatus:
          "$ref": "#/components/schemas/AttestationKeyStatus"
          description: Status of the key, derived at read time. When more than one status applies, the order of precedence is `deleted`, `expired`, `rotation-due`, `active`.
        createdAt:
          type: number
          format: double
          description: Time the key was created, in epoch milliseconds.
        updatedAt:
          type: number
          format: double
          description: Time the key was last updated, in epoch milliseconds.
      required:
      - keyName
      - publicKeyFingerprint
      - rotation
      - keyStatus
      - createdAt
      - updatedAt
      type: object
    AttestationRotation:
      description: Key rotation settings.
      properties:
        policyDays:
          type: number
          format: double
          description: Rotation period, in days.
        nextRotationTS:
          type: number
          format: double
          description: Time when the key is next due for rotation, in epoch milliseconds. The server computes this value from `policyDays`.
      required:
      - policyDays
      - nextRotationTS
      type: object
      additionalProperties: false
    AttestationKeyStatus:
      description: |-
        Status of the key. The status is derived at read time and is never stored.
        - `active`: The key is healthy.
        - `rotation-due`: The key is within 7 days of `nextRotationTS`.
        - `expired`: The key is past `nextRotationTS`.
        - `deleted`: The key is soft-deleted. This value takes precedence over the rotation-based values.
      enum:
      - active
      - rotation-due
      - expired
      - deleted
      type: string
```

