---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Asset commands

* [getAssets](#getassets)
* [getAssetGroup](#getassetgroup)
* [createAssetGroup](#createassetgroup)
* [deleteAssetGroup](#deleteassetgroup)
* [setAssetGroup](#setassetgroup)
* [getAssetSchema](#getassetschema)
* [getAssetSchemaFieldOptions](#getassetschemafieldoptions)

### getAssets

***

Retrieves assets from the Cortex platform using optional filter criteria. If no filter arguments are supplied, the command returns a list of assets.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

<table><thead><tr><th width="210.30859375">Argument Name</th><th width="323.5703125">Description</th><th>Required</th></tr></thead><tbody><tr><td>page_size</td><td>The number of assets to return per page. Maximum is 5000; a value of 0 returns the maximum. Default is 100.</td><td>Optional</td></tr><tr><td>page_number</td><td>The page number for the assets to return for pagination. Default is 0.</td><td>Optional</td></tr><tr><td>asset_names</td><td>A comma-separated list of asset names to search for.</td><td>Optional</td></tr><tr><td>asset_types</td><td>A comma-separated list of asset types to search for.</td><td>Optional</td></tr><tr><td>asset_tags</td><td>A JSON encoded string representing a list of tag:value pairs to search for.</td><td>Optional</td></tr><tr><td>asset_ids</td><td>A comma-separated list of asset IDs to search for.</td><td>Optional</td></tr><tr><td>asset_providers</td><td>A comma-separated list of asset providers to search for.</td><td>Optional</td></tr><tr><td>asset_realms</td><td>A comma-separated list of asset realms to search for.</td><td>Optional</td></tr><tr><td>asset_groups</td><td>A comma-separated list of asset group names to search for.</td><td>Optional</td></tr><tr><td>asset_categories</td><td>A comma-separated list of asset categories to search for.</td><td>Optional</td></tr><tr><td>asset_classes</td><td>A comma-separated list of asset classes to search for. Possible values are: AI, API, Application, Code, Compute, Data, Device, External Surface, Identity, Management, Network, Organization, Other, Security Services.</td><td>Optional</td></tr><tr><td>software_package_versions</td><td>A comma-separated list of software package versions to search for.</td><td>Optional</td></tr><tr><td>kubernetes_cluster_versions</td><td>A comma-separated list of Kubernetes cluster versions to search for.</td><td>Optional</td></tr><tr><td>filter_object</td><td>A JSON string representing a raw filter object. If provided, this overrides all other filter arguments (asset_names, asset_types, asset_tags, asset_ids, asset_providers, asset_realms, asset_categories, asset_classes, software_package_versions, kubernetes_cluster_versions).</td><td>Optional</td></tr><tr><td>get_enriched_asset_data</td><td>Whether to include enriched asset data in the response (the normalized, raw, and extended fields of each asset). Because one additional API call is made per returned asset, this is supported for up to 10 assets. Set page_size to 10 or lower and provide no more than 10 asset_ids, otherwise the command returns an error. Note that the default page_size of 100 exceeds this limit. Possible values are: true, false. Default is false.</td><td>Optional</td></tr></tbody></table>

</details>

<details>

<summary>Outputs</summary>

**Core.Asset.name** _string_

The name of the asset.

**Core.Asset.provider** _string_

The asset provider.

**Core.Asset.id** _string_

The ID of the asset.

**Core.Asset.external\_provider\_id** _string_

The external provider ID of the asset.

**Core.Asset.first\_observed** _number_

The first time the asset was observed.

**Core.Asset.realm** _string_

The realm of the asset.

**Core.Asset.last\_observed** _number_

The last time the asset was observed.

**Core.Asset.strong\_id** _string_

The strong ID of the asset.

**Core.Asset.type\_\_id** _string_

The type ID.

**Core.Asset.type\_\_name** _string_

The type name.

**Core.Asset.type\_\_category** _string_

The type category.

**Core.Asset.type\_\_class** _string_

The type class.

**Core.Asset.type\_\_is\_resource** _boolean_

Whether the type is a resource.

**Core.Asset.cloud\_\_region** _string_

The cloud region.

**Core.Asset.group\_ids** _number_

Asset group IDs.

**Core.Asset.tags** _unknown_

Asset tags.

**Core.Asset.issues\_critical** _number_

Critical issues count.

**Core.Asset.cases\_critical** _number_

Critical cases count.

**Core.Asset.issues\_breakdown** _unknown_

Issues breakdown.

**Core.Asset.cases\_breakdown** _unknown_

Cases breakdown.

**Core.Asset.related\_issues.critical\_issues** _number_

Related critical issues count.

**Core.Asset.related\_issues.issues\_breakdown** _unknown_

Related issues breakdown.

**Core.Asset.related\_cases.critical\_cases** _number_

Related critical cases count.

**Core.Asset.related\_cases.cases\_breakdown** _unknown_

Related cases breakdown.

</details>

### getAssetGroup

***

Searches for asset groups from the Cortex platform using one or more filter criteria.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name  | Description                                                                                                                                                                                                              | Required |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| names          | A comma-separated list of asset group names to filter by.                                                                                                                                                                | Optional |
| type           | Filter by asset group type.                                                                                                                                                                                              | Optional |
| descriptions   | A comma-separated list of descriptions to filter by.                                                                                                                                                                     | Optional |
| ids            | A comma-separated list of asset group IDs to filter by.                                                                                                                                                                  | Optional |
| sort\_order    | The sort order for results. Possible values: ASC, DESC. Possible values are: ASC, DESC. Default is DESC.                                                                                                                 | Optional |
| created\_by    | A comma-separated list of creator names to filter by.                                                                                                                                                                    | Optional |
| modified\_by   | A comma-separated list of modifier names to filter by.                                                                                                                                                                   | Optional |
| limit          | Maximum number of results to return. Default is 50.                                                                                                                                                                      | Optional |
| filter\_object | A JSON string representing a raw filter object. If provided, this overrides all other filter arguments (names, type, descriptions, ids, created\_by, modified\_by). Cannot be used together with other filter arguments. | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.AssetGroups.id** _number_

The unique identifier of the asset group.

**Core.AssetGroups.name** _string_

The name of the asset group.

**Core.AssetGroups.type** _string_

The type of the asset group.

**Core.AssetGroups.created\_by** _string_

The user who created the asset group.

**Core.AssetGroups.creation\_time** _number_

The creation timestamp of the asset group.

**Core.AssetGroups.created\_by\_email** _string_

The email of the user who created the asset group.

**Core.AssetGroups.last\_update\_time** _number_

The last update timestamp of the asset group.

**Core.AssetGroups.modified\_by** _string_

The user who last modified the asset group.

**Core.AssetGroups.modified\_by\_email** _string_

The email of the user who last modified the asset group.

**Core.AssetGroups.description** _string_

The description of the asset group.

**Core.AssetGroups.filter** _unknown_

The filter conditions of the asset group.

**Core.AssetGroups.membership\_predicate** _unknown_

The membership predicate defining asset group membership criteria.

**Core.AssetGroups.is\_used\_by\_sbac** _boolean_

Whether the asset group is used by SBAC.

</details>

### createAssetGroup

***

Creates an asset group, either from a fixed list of specific assets or from assets that automatically match a filter you define.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name      | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Required |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| group\_name        | The name of the asset group.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Required |
| group\_type        | The type of the asset group. Possible values are: Static, Dynamic.                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Required |
| group\_description | The description of the asset group.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Optional |
| membership\_json   | Define the filter conditions for selecting which assets to be included in the Asset Group. Required for Dynamic groups. For Static groups, either this or asset\_ids must be provided. The JSON schema must match the format required in the API documentation: [https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/asset-groups#post-public\_api-v1-asset-groups-update-group\_id](https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/asset-groups#post-public_api-v1-asset-groups-update-group_id). | Optional |
| asset\_ids         | A comma-separated list of asset IDs to add to the static group. Only valid for Static groups. If provided alongside membership\_json, asset\_ids takes precedence.                                                                                                                                                                                                                                                                                                                                                                    | Optional |

</details>

There are no outputs for this command.

### deleteAssetGroup

***

Deletes an asset group. This does not delete the assets themselves, only the group that references them.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name | Description                          | Required |
| ------------- | ------------------------------------ | -------- |
| group\_id     | The ID of the asset group to delete. | Required |

</details>

There are no outputs for this command.

### setAssetGroup

***

Updates an existing asset group's name, description, or membership filter.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name      | Description                                                                                                                                                                                                                                                                                                                                                                                                                                     | Required |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| group\_id          | The ID of the asset group to update.                                                                                                                                                                                                                                                                                                                                                                                                            | Required |
| group\_name        | The name of the asset group.                                                                                                                                                                                                                                                                                                                                                                                                                    | Required |
| group\_type        | The type of the asset group. Possible values are: Static, Dynamic.                                                                                                                                                                                                                                                                                                                                                                              | Required |
| group\_description | The description of the asset group.                                                                                                                                                                                                                                                                                                                                                                                                             | Optional |
| membership\_json   | Define the filter conditions for selecting which assets to be included in a dynamic Asset Group. The JSON schema must match the format required in the API documentation: [https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/asset-groups#post-public\_api-v1-asset-groups-update-group\_id](https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/asset-groups#post-public_api-v1-asset-groups-update-group_id). | Required |

</details>

There are no outputs for this command.

### getAssetSchema

***

Gets the schema of the asset inventory.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

There are no input arguments for this command.

<details>

<summary>Outputs</summary>

**Core.AssetSchema.field\_pretty\_name** _string_

The human-readable name of the asset schema field.

**Core.AssetSchema.field\_name** _string_

The internal name of the asset schema field.

**Core.AssetSchema.data\_type** _string_

The data type of the asset schema field.

</details>

### getAssetSchemaFieldOptions

***

Gets the possible values of a specified field in the asset schema for fields of type 'ENUM'

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                                                                                  | Required |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------- | -------- |
| field\_name   | The name of the field to get options for. You can use getAssetSchema to retrieve the schema. The field must be of type ENUM. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.AssetSchemaOptions.pretty\_name** _string_

The human-readable label for the enum option.

**Core.AssetSchemaOptions.name** _string_

The internal name of the enum option.

**Core.AssetSchemaOptions.field** _string_

The schema field this option belongs to.

</details>
