# Models
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cloud-workload-protection/models, xdr-api/cloud-workload-protection/models, cortex-cloud-api/cloud-workload-protection/models

## The FilterObject object

Schemas:
- `AndConnectorNode` (object)
  - `AND` (array of `FilterObject`)
- `ConnectorNode` (object)
  - oneOf:
    - `AndConnectorNode`
    - `OrConnectorNode`
  - (object)
- `FilterObject` () Asset Scope Filter.: Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
  - oneOf:
    - `ConnectorNode`
    - `TerminalNode`
  - (): Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
- `OrConnectorNode` (object)
  - `OR` (array of `FilterObject`)
- `TerminalNode` (object)
  - `SEARCH_FIELD` (string): Defines the Field to be searched.
  - `SEARCH_TYPE` (string): Defines the comparison operator to use for this filter.
  - `SEARCH_VALUE` (string): Defines the value to be searched.

## The ConnectorNode object

Schemas:
- `AndConnectorNode` (object)
  - `AND` (array of `FilterObject`)
- `ConnectorNode` (object)
  - oneOf:
    - `AndConnectorNode`
    - `OrConnectorNode`
  - (object)
- `FilterObject` () Asset Scope Filter.: Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
  - oneOf:
    - `ConnectorNode`
    - `TerminalNode`
  - (): Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
- `OrConnectorNode` (object)
  - `OR` (array of `FilterObject`)
- `TerminalNode` (object)
  - `SEARCH_FIELD` (string): Defines the Field to be searched.
  - `SEARCH_TYPE` (string): Defines the comparison operator to use for this filter.
  - `SEARCH_VALUE` (string): Defines the value to be searched.

## The AndConnectorNode object

Schemas:
- `AndConnectorNode` (object)
  - `AND` (array of `FilterObject`)
- `ConnectorNode` (object)
  - oneOf:
    - `AndConnectorNode`
    - `OrConnectorNode`
  - (object)
- `FilterObject` () Asset Scope Filter.: Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
  - oneOf:
    - `ConnectorNode`
    - `TerminalNode`
  - (): Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
- `OrConnectorNode` (object)
  - `OR` (array of `FilterObject`)
- `TerminalNode` (object)
  - `SEARCH_FIELD` (string): Defines the Field to be searched.
  - `SEARCH_TYPE` (string): Defines the comparison operator to use for this filter.
  - `SEARCH_VALUE` (string): Defines the value to be searched.

## The OrConnectorNode object

Schemas:
- `AndConnectorNode` (object)
  - `AND` (array of `FilterObject`)
- `ConnectorNode` (object)
  - oneOf:
    - `AndConnectorNode`
    - `OrConnectorNode`
  - (object)
- `FilterObject` () Asset Scope Filter.: Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
  - oneOf:
    - `ConnectorNode`
    - `TerminalNode`
  - (): Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
- `OrConnectorNode` (object)
  - `OR` (array of `FilterObject`)
- `TerminalNode` (object)
  - `SEARCH_FIELD` (string): Defines the Field to be searched.
  - `SEARCH_TYPE` (string): Defines the comparison operator to use for this filter.
  - `SEARCH_VALUE` (string): Defines the value to be searched.

## The TerminalNode object

Schemas:
- `TerminalNode` (object)
  - `SEARCH_FIELD` (string): Defines the Field to be searched.
  - `SEARCH_TYPE` (string): Defines the comparison operator to use for this filter.
  - `SEARCH_VALUE` (string): Defines the value to be searched.

## The VendorSpecificConfig object

Schemas:
- `DockerhubSpecificConfig` (object) DockerHub.: Properties of a Dockerhub connector.
  - Properties of a Dockerhub connector.
  - `repository` (string): *Optional*. The Docker Hub repository to scan.
- `GitlabSpecificConfig` (object) GitLab.: Properties of a GitLab connector.
  - Properties of a GitLab connector.
  - `api_domain_name` (string): *Optional*. The API domain name to use for the scan.
  - `group_ids` (string): *Optional*. The group IDs to scan.
  - `project_ids` (string): *Optional*. The project IDs to scan.
- `OpenShiftSpecificConfig` (object) OpenShift.: Properties of an OpenShift connector.
  - Properties of an OpenShift connector.
  - `cluster_asset_id` (string): The asset ID associated with the cluster.
  - `cluster_asset_type_id` (string): The asset type ID of the cluster.
  - `cluster_id` (string): The unique identifier of the OpenShift cluster.
  - `cluster_name` (string): The name of the OpenShift cluster.
  - `cluster_realm` (string): The realm or environment in which the cluster resides.
- `VendorSpecificConfig` (object): Vendor specific configuration options for scanning.
  - oneOf:
    - `GitlabSpecificConfig`
    - `DockerhubSpecificConfig`
    - `OpenShiftSpecificConfig`
  - (object): Vendor specific configuration options for scanning.

## The OpenShiftSpecificConfig object

Schemas:
- `OpenShiftSpecificConfig` (object) OpenShift.: Properties of an OpenShift connector.
  - Properties of an OpenShift connector.
  - `cluster_asset_id` (string): The asset ID associated with the cluster.
  - `cluster_asset_type_id` (string): The asset type ID of the cluster.
  - `cluster_id` (string): The unique identifier of the OpenShift cluster.
  - `cluster_name` (string): The name of the OpenShift cluster.
  - `cluster_realm` (string): The realm or environment in which the cluster resides.

## The DockerhubSpecificConfig object

Schemas:
- `DockerhubSpecificConfig` (object) DockerHub.: Properties of a Dockerhub connector.
  - Properties of a Dockerhub connector.
  - `repository` (string): *Optional*. The Docker Hub repository to scan.

## The GitlabSpecificConfig object

Schemas:
- `GitlabSpecificConfig` (object) GitLab.: Properties of a GitLab connector.
  - Properties of a GitLab connector.
  - `api_domain_name` (string): *Optional*. The API domain name to use for the scan.
  - `group_ids` (string): *Optional*. The group IDs to scan.
  - `project_ids` (string): *Optional*. The project IDs to scan.

## The InitialScanConfiguration object

Schemas:
- `InitialScanConfiguration` (object)
  - `mode` (string, default `ALL`, enum: ALL, LATEST_TAG, TAGS_MODIFIED_DAYS): Specifies the initial scan configuration mode. * `ALL` — Scans all container images, including every tag, in all discovered repositories. * `LATEST_TAG` — Scans only images tagged as `latest` in all discovered repositories. * `TAGS_MODIFIED_DAYS` — Scans images in each repository modified within the last *X* days, where *X* is set via an argument. You can select a range of up to 90 days for the scan.
  - `numDays` (integer): Number of days for the scan mode `lastNDays`

## The Vendor object

Schemas:
- `Vendor` (string, enum: DOCKER, JFROG, SONATYPE, DOCKER_HUB, HARBOR, GITLAB_CONTAINER_REGISTRY, OPENSHIFT): Name of the registry vendor.
  - (string, enum: DOCKER, JFROG, SONATYPE, DOCKER_HUB, HARBOR, GITLAB_CONTAINER_REGISTRY, OPENSHIFT): Name of the registry vendor.

## The ScanningMode object

Schemas:
- `ScanningMode` (string, enum: CLOUD, OUTPOST, BROKER, NOT_APPLICABLE, KAPI): The scanning mode used by the connector
  - (string, enum: CLOUD, OUTPOST, BROKER, NOT_APPLICABLE, KAPI): The scanning mode used by the connector

## The Provider object

Schemas:
- `Provider` (string, enum: AWS, GCP, AZURE): Specifies the cloud provider for the Cortex environment to use for registry scanning.
  - (string, enum: AWS, GCP, AZURE): Specifies the cloud provider for the Cortex environment to use for registry scanning.

## The RegistryType object

Schemas:
- `RegistryType` (string, enum: CLOUD_HOSTED, SELF_HOSTED): The type of registry.
  - (string, enum: CLOUD_HOSTED, SELF_HOSTED): The type of registry.

## The BrokerType object

Schemas:
- `BrokerType` (string, enum: BROKER_VM, BROKER_CLUSTER): Indicates the Broker VM type used by the Outpost.
  - (string, enum: BROKER_VM, BROKER_CLUSTER): Indicates the Broker VM type used by the Outpost.

## The FilterType object

Schemas:
- `FilterType` (string, enum: INCLUDE, EXCLUDE)
  - (string, enum: INCLUDE, EXCLUDE)

## The PublicAPIErrorMetadata object

Schemas:
- `Code` (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
  - (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
- `PublicAPIErrorMetadata` (object): Details for the PublicAPIError
  - Details for the PublicAPIError
  - `code` (`Code`, required)

## The PublicAPIErrorResponse object

Schemas:
- `Code` (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
  - (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
- `PublicAPIErrorMetadata` (object): Details for the PublicAPIError
  - Details for the PublicAPIError
  - `code` (`Code`, required)
- `PublicAPIErrorResponse` (object)
  - `err_msg` (string, required): The error message
  - `metadata` (`PublicAPIErrorMetadata`, required)

## The UnmanagedRegistryConnectorPublicAPIObject object

Schemas:
- `AndConnectorNode` (object)
  - `AND` (array of `FilterObject`)
- `BrokerType` (string, enum: BROKER_VM, BROKER_CLUSTER): Indicates the Broker VM type used by the Outpost.
  - (string, enum: BROKER_VM, BROKER_CLUSTER): Indicates the Broker VM type used by the Outpost.
- `ConnectorNode` (object)
  - oneOf:
    - `AndConnectorNode`
    - `OrConnectorNode`
  - (object)
- `DockerhubSpecificConfig` (object) DockerHub.: Properties of a Dockerhub connector.
  - Properties of a Dockerhub connector.
  - `repository` (string): *Optional*. The Docker Hub repository to scan.
- `FilterObject` () Asset Scope Filter.: Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
  - oneOf:
    - `ConnectorNode`
    - `TerminalNode`
  - (): Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
- `FilterType` (string, enum: INCLUDE, EXCLUDE)
  - (string, enum: INCLUDE, EXCLUDE)
- `GitlabSpecificConfig` (object) GitLab.: Properties of a GitLab connector.
  - Properties of a GitLab connector.
  - `api_domain_name` (string): *Optional*. The API domain name to use for the scan.
  - `group_ids` (string): *Optional*. The group IDs to scan.
  - `project_ids` (string): *Optional*. The project IDs to scan.
- `InitialScanConfiguration` (object)
  - `mode` (string, default `ALL`, enum: ALL, LATEST_TAG, TAGS_MODIFIED_DAYS): Specifies the initial scan configuration mode. * `ALL` — Scans all container images, including every tag, in all discovered repositories. * `LATEST_TAG` — Scans only images tagged as `latest` in all discovered repositories. * `TAGS_MODIFIED_DAYS` — Scans images in each repository modified within the last *X* days, where *X* is set via an argument. You can select a range of up to 90 days for the scan.
  - `numDays` (integer): Number of days for the scan mode `lastNDays`
- `OpenShiftSpecificConfig` (object) OpenShift.: Properties of an OpenShift connector.
  - Properties of an OpenShift connector.
  - `cluster_asset_id` (string): The asset ID associated with the cluster.
  - `cluster_asset_type_id` (string): The asset type ID of the cluster.
  - `cluster_id` (string): The unique identifier of the OpenShift cluster.
  - `cluster_name` (string): The name of the OpenShift cluster.
  - `cluster_realm` (string): The realm or environment in which the cluster resides.
- `OrConnectorNode` (object)
  - `OR` (array of `FilterObject`)
- `Provider` (string, enum: AWS, GCP, AZURE): Specifies the cloud provider for the Cortex environment to use for registry scanning.
  - (string, enum: AWS, GCP, AZURE): Specifies the cloud provider for the Cortex environment to use for registry scanning.
- `RegistryType` (string, enum: CLOUD_HOSTED, SELF_HOSTED): The type of registry.
  - (string, enum: CLOUD_HOSTED, SELF_HOSTED): The type of registry.
- `ScanningMode` (string, enum: CLOUD, OUTPOST, BROKER, NOT_APPLICABLE, KAPI): The scanning mode used by the connector
  - (string, enum: CLOUD, OUTPOST, BROKER, NOT_APPLICABLE, KAPI): The scanning mode used by the connector
- `TerminalNode` (object)
  - `SEARCH_FIELD` (string): Defines the Field to be searched.
  - `SEARCH_TYPE` (string): Defines the comparison operator to use for this filter.
  - `SEARCH_VALUE` (string): Defines the value to be searched.
- `UnmanagedRegistryConnectorPublicAPIObject` (object)
  - `allow_static_ips` (boolean): *Optional*. Indicates whether static IP addresses are allowed.
  - `asset_scope_filters` (`FilterObject`)
  - `auth_token` (string, required): Token to authenticate the request.
  - `broker_id` (string): The broker ID.
  - `broker_type` ()
    - allOf:
      - `BrokerType`
  - `ca_certificate` (string): *Optional*. The CA certificate used for authentication.
  - `cloud_provider` (`Provider`)
  - `connector_id` (string): The connector ID.
  - `enabled` (boolean, default `true`): Indicates whether the connector is enabled.
  - `filter_type` (default `INCLUDE`): Controls whether `asset_scope_filters` act as an inclusion or exclusion filter.
    - allOf:
      - `FilterType`
    - (default `INCLUDE`): Controls whether `asset_scope_filters` act as an inclusion or exclusion filter.
  - `initial_scan_configuration` (`InitialScanConfiguration`, required)
  - `insecure_pull` (boolean, required): When set to `true`, allows image pulls from insecure registries.
  - `ip_identifier` (string): *Optional*. The identifier associated with the IP address.
  - `name` (string, required): Name of the registry connector.
  - `outpost_id` (string): The outpost ID.
  - `password` (string, required): The password for authentication.
  - `region` (string, required): Specifies the region to use for registry scanning. As a best practice, choose the region closest to your registry deployment to achieve the best scanning throughput and potentially reduce cloud costs.
  - `registry_type` (`RegistryType`)
  - `repository` (string): *Optional*. The repository used for image discovery.
  - `scanning_mode` (`ScanningMode`, required)
  - `tenant_id` (string): The tenant ID
  - `url` (string, required): The URL of the registry.
  - `username` (string, required): The username for authentication.
  - `vendor` (`Vendor`, required)
  - `vendor_specific_configuration` (`VendorSpecificConfig`)
- `Vendor` (string, enum: DOCKER, JFROG, SONATYPE, DOCKER_HUB, HARBOR, GITLAB_CONTAINER_REGISTRY, OPENSHIFT): Name of the registry vendor.
  - (string, enum: DOCKER, JFROG, SONATYPE, DOCKER_HUB, HARBOR, GITLAB_CONTAINER_REGISTRY, OPENSHIFT): Name of the registry vendor.
- `VendorSpecificConfig` (object): Vendor specific configuration options for scanning.
  - oneOf:
    - `GitlabSpecificConfig`
    - `DockerhubSpecificConfig`
    - `OpenShiftSpecificConfig`
  - (object): Vendor specific configuration options for scanning.

## The GetUnmanagedRegistryConnectorResponse object

Schemas:
- `AndConnectorNode` (object)
  - `AND` (array of `FilterObject`)
- `BrokerType` (string, enum: BROKER_VM, BROKER_CLUSTER): Indicates the Broker VM type used by the Outpost.
  - (string, enum: BROKER_VM, BROKER_CLUSTER): Indicates the Broker VM type used by the Outpost.
- `ConnectorNode` (object)
  - oneOf:
    - `AndConnectorNode`
    - `OrConnectorNode`
  - (object)
- `DockerhubSpecificConfig` (object) DockerHub.: Properties of a Dockerhub connector.
  - Properties of a Dockerhub connector.
  - `repository` (string): *Optional*. The Docker Hub repository to scan.
- `FilterObject` () Asset Scope Filter.: Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
  - oneOf:
    - `ConnectorNode`
    - `TerminalNode`
  - (): Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
- `FilterType` (string, enum: INCLUDE, EXCLUDE)
  - (string, enum: INCLUDE, EXCLUDE)
- `GetUnmanagedRegistryConnectorResponse` (object)
  - `allow_static_ips` (boolean): *Optional*. Indicates whether static IP addresses are allowed.
  - `asset_scope_filters` (`FilterObject`)
  - `auth_token` (string): Authentication token used to authorize requests to the API.
  - `broker_id` (string): The broker ID.
  - `broker_type` ()
    - allOf:
      - `BrokerType`
  - `ca_certificate` (string): *Optional*. The CA certificate used for authentication.
  - `cloud_provider` (`Provider`)
  - `connector_id` (string): The connector ID.
  - `enabled` (boolean, default `true`): Indicates whether the connector is enabled.
  - `filter_type` (default `INCLUDE`): Controls whether `asset_scope_filters` act as an inclusion or exclusion filter.
    - allOf:
      - `FilterType`
    - (default `INCLUDE`): Controls whether `asset_scope_filters` act as an inclusion or exclusion filter.
  - `initial_scan_configuration` (`InitialScanConfiguration`)
  - `insecure_pull` (boolean): When set to `true`, allows image pulls from insecure registries.
  - `ip_identifier` (string): *Optional*. The identifier associated with the IP address.
  - `name` (string): The name of the registry connector.
  - `outpost_id` (string): The outpost ID.
  - `password` (string): The password for authentication.
  - `region` (string): The region of the connector.
  - `registry_type` (`RegistryType`)
  - `repository` (string): *Optional*. The repository used for image discovery.
  - `scanning_mode` (`ScanningMode`)
  - `tenant_id` (string): The tenant ID
  - `url` (string): The URL of the registry.
  - `username` (string): The username for authentication.
  - `vendor` (`Vendor`)
  - `vendor_specific_configuration` (`VendorSpecificConfig`)
- `GitlabSpecificConfig` (object) GitLab.: Properties of a GitLab connector.
  - Properties of a GitLab connector.
  - `api_domain_name` (string): *Optional*. The API domain name to use for the scan.
  - `group_ids` (string): *Optional*. The group IDs to scan.
  - `project_ids` (string): *Optional*. The project IDs to scan.
- `InitialScanConfiguration` (object)
  - `mode` (string, default `ALL`, enum: ALL, LATEST_TAG, TAGS_MODIFIED_DAYS): Specifies the initial scan configuration mode. * `ALL` — Scans all container images, including every tag, in all discovered repositories. * `LATEST_TAG` — Scans only images tagged as `latest` in all discovered repositories. * `TAGS_MODIFIED_DAYS` — Scans images in each repository modified within the last *X* days, where *X* is set via an argument. You can select a range of up to 90 days for the scan.
  - `numDays` (integer): Number of days for the scan mode `lastNDays`
- `OpenShiftSpecificConfig` (object) OpenShift.: Properties of an OpenShift connector.
  - Properties of an OpenShift connector.
  - `cluster_asset_id` (string): The asset ID associated with the cluster.
  - `cluster_asset_type_id` (string): The asset type ID of the cluster.
  - `cluster_id` (string): The unique identifier of the OpenShift cluster.
  - `cluster_name` (string): The name of the OpenShift cluster.
  - `cluster_realm` (string): The realm or environment in which the cluster resides.
- `OrConnectorNode` (object)
  - `OR` (array of `FilterObject`)
- `Provider` (string, enum: AWS, GCP, AZURE): Specifies the cloud provider for the Cortex environment to use for registry scanning.
  - (string, enum: AWS, GCP, AZURE): Specifies the cloud provider for the Cortex environment to use for registry scanning.
- `RegistryType` (string, enum: CLOUD_HOSTED, SELF_HOSTED): The type of registry.
  - (string, enum: CLOUD_HOSTED, SELF_HOSTED): The type of registry.
- `ScanningMode` (string, enum: CLOUD, OUTPOST, BROKER, NOT_APPLICABLE, KAPI): The scanning mode used by the connector
  - (string, enum: CLOUD, OUTPOST, BROKER, NOT_APPLICABLE, KAPI): The scanning mode used by the connector
- `TerminalNode` (object)
  - `SEARCH_FIELD` (string): Defines the Field to be searched.
  - `SEARCH_TYPE` (string): Defines the comparison operator to use for this filter.
  - `SEARCH_VALUE` (string): Defines the value to be searched.
- `Vendor` (string, enum: DOCKER, JFROG, SONATYPE, DOCKER_HUB, HARBOR, GITLAB_CONTAINER_REGISTRY, OPENSHIFT): Name of the registry vendor.
  - (string, enum: DOCKER, JFROG, SONATYPE, DOCKER_HUB, HARBOR, GITLAB_CONTAINER_REGISTRY, OPENSHIFT): Name of the registry vendor.
- `VendorSpecificConfig` (object): Vendor specific configuration options for scanning.
  - oneOf:
    - `GitlabSpecificConfig`
    - `DockerhubSpecificConfig`
    - `OpenShiftSpecificConfig`
  - (object): Vendor specific configuration options for scanning.

## The Code object

Schemas:
- `Code` (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
  - (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported

## The err\_code object

Schemas:
- `err_code` (string): HTTP response code.
  - (string): HTTP response code.

## The err\_msg object

Schemas:
- `err_msg` (string): Error message.
  - (string): Error message.

## The err\_extra object

Schemas:
- `err_extra` (string): Additional information describing the error.
  - (string): Additional information describing the error.

## The EvaluationMode object

Schemas:
- `EvaluationMode` (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
  - (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes

## The EvaluationStage object

Schemas:
- `EvaluationStage` (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
  - (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages

## The GetPoliciesResponse object

Schemas:
- `EvaluationMode` (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
  - (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
- `EvaluationStage` (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
  - (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
- `GetPoliciesResponse` (array of `PolicyData`): The response you get when calling the `get policies` path
  - (array of `PolicyData`): The response you get when calling the `get policies` path
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
- `PolicyData` (object): The schema of a policy
  - The schema of a policy
  - `action` (`PolicyAction`, required)
  - `assetGroups` (array of string)
  - `assetGroupsIDs` (array of integer, required)
  - `assetScope` (string byte)
  - `condition` (string byte, required): The `condition` field is only required for non-compliance policies.
  - `createdAt` (string date-time)
  - `createdBy` (string)
  - `description` (string, required)
  - `disabled` (boolean)
  - `evaluationModes` (array of `EvaluationMode`)
  - `evaluationStage` (`EvaluationStage`, required)
  - `exception` (string byte)
  - `id` (string)
  - `missingInformationAction` (`PolicyAction`, required)
  - `modifiedAt` (string date-time)
  - `name` (string, required)
  - `remediationGuidance` (string)
  - `revision` (integer)
  - `rulesIds` (array of string, required): The UUIDs of the rules that define the condition The `rulesIds` field is only required for non-compliance policies.
  - `severity` (`PolicySeverity`, required)
  - `type` (`PolicyType`, required)
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
- `PolicyType` (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
  - (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types

## The PolicyAction object

Schemas:
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions

## The PolicyData object

Schemas:
- `EvaluationMode` (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
  - (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
- `EvaluationStage` (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
  - (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
- `PolicyData` (object): The schema of a policy
  - The schema of a policy
  - `action` (`PolicyAction`, required)
  - `assetGroups` (array of string)
  - `assetGroupsIDs` (array of integer, required)
  - `assetScope` (string byte)
  - `condition` (string byte, required): The `condition` field is only required for non-compliance policies.
  - `createdAt` (string date-time)
  - `createdBy` (string)
  - `description` (string, required)
  - `disabled` (boolean)
  - `evaluationModes` (array of `EvaluationMode`)
  - `evaluationStage` (`EvaluationStage`, required)
  - `exception` (string byte)
  - `id` (string)
  - `missingInformationAction` (`PolicyAction`, required)
  - `modifiedAt` (string date-time)
  - `name` (string, required)
  - `remediationGuidance` (string)
  - `revision` (integer)
  - `rulesIds` (array of string, required): The UUIDs of the rules that define the condition The `rulesIds` field is only required for non-compliance policies.
  - `severity` (`PolicySeverity`, required)
  - `type` (`PolicyType`, required)
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
- `PolicyType` (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
  - (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types

## The PolicySeverity object

Schemas:
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities

## The PolicyType object

Schemas:
- `PolicyType` (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
  - (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types

## The GetPoliciesResponseV2 object

Schemas:
- `EvaluationMode` (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
  - (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
- `EvaluationStage` (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
  - (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
- `GetPoliciesResponseV2` (array of `PolicyGetResponseDataV2`): The response you get when calling the `get policies V2` path
  - (array of `PolicyGetResponseDataV2`): The response you get when calling the `get policies V2` path
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
- `PolicyGetResponseDataV2` (object): The schema of a returned policy
  - The schema of a returned policy
  - `action` (`PolicyAction`, required)
  - `assetGroups` (array of string, required)
  - `assetGroupsIDs` (array of integer, required)
  - `assetScope` (string byte, required)
  - `condition` (string byte, required)
  - `createdAt` (string date-time, required)
  - `createdBy` (string, required)
  - `description` (string, required)
  - `disabled` (boolean, required)
  - `evaluationModes` (array of `EvaluationMode`, required)
  - `evaluationStage` (`EvaluationStage`, required)
  - `exception` (string byte, required)
  - `gracePeriod` (string, required): Grace period duration string in days
  - `id` (string, required)
  - `missingInformationAction` (`PolicyAction`)
  - `modifiedAt` (string date-time, required)
  - `name` (string, required)
  - `policyRules` (array of `PolicyRuleGetResponseData`, required): Array of policy_rule objects related to the policy
  - `remediationGuidance` (string, required)
  - `revision` (integer, required)
  - `severity` (`PolicySeverity`, required)
  - `type` (`PolicyType`, required)
  - `unifiedPolicyId` (string)
  - `usingSystemAssetGroups` (boolean, required)
- `PolicyRuleGetResponseData` (object): The schema of policy_rule object
  - The schema of policy_rule object
  - `action` (`PolicyAction`, required)
  - `id` (string, required)
  - `policy_id` (string, required)
  - `policy_revision` (integer, required)
  - `remediation_guidance` (string, required)
  - `rule_id` (string, required)
  - `rule_name` (string, required)
  - `severity` (`PolicySeverity`, required)
  - `user_remediation_guidance` (string, required): Additional remediation guidance that can be added to the rule’s predefined guidance.
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
- `PolicyType` (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
  - (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types

## The PolicyGetResponseDataV2 object

Schemas:
- `EvaluationMode` (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
  - (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
- `EvaluationStage` (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
  - (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
- `PolicyGetResponseDataV2` (object): The schema of a returned policy
  - The schema of a returned policy
  - `action` (`PolicyAction`, required)
  - `assetGroups` (array of string, required)
  - `assetGroupsIDs` (array of integer, required)
  - `assetScope` (string byte, required)
  - `condition` (string byte, required)
  - `createdAt` (string date-time, required)
  - `createdBy` (string, required)
  - `description` (string, required)
  - `disabled` (boolean, required)
  - `evaluationModes` (array of `EvaluationMode`, required)
  - `evaluationStage` (`EvaluationStage`, required)
  - `exception` (string byte, required)
  - `gracePeriod` (string, required): Grace period duration string in days
  - `id` (string, required)
  - `missingInformationAction` (`PolicyAction`)
  - `modifiedAt` (string date-time, required)
  - `name` (string, required)
  - `policyRules` (array of `PolicyRuleGetResponseData`, required): Array of policy_rule objects related to the policy
  - `remediationGuidance` (string, required)
  - `revision` (integer, required)
  - `severity` (`PolicySeverity`, required)
  - `type` (`PolicyType`, required)
  - `unifiedPolicyId` (string)
  - `usingSystemAssetGroups` (boolean, required)
- `PolicyRuleGetResponseData` (object): The schema of policy_rule object
  - The schema of policy_rule object
  - `action` (`PolicyAction`, required)
  - `id` (string, required)
  - `policy_id` (string, required)
  - `policy_revision` (integer, required)
  - `remediation_guidance` (string, required)
  - `rule_id` (string, required)
  - `rule_name` (string, required)
  - `severity` (`PolicySeverity`, required)
  - `user_remediation_guidance` (string, required): Additional remediation guidance that can be added to the rule’s predefined guidance.
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
- `PolicyType` (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
  - (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types

## The PolicyRuleGetResponseData object

Schemas:
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
- `PolicyRuleGetResponseData` (object): The schema of policy_rule object
  - The schema of policy_rule object
  - `action` (`PolicyAction`, required)
  - `id` (string, required)
  - `policy_id` (string, required)
  - `policy_revision` (integer, required)
  - `remediation_guidance` (string, required)
  - `rule_id` (string, required)
  - `rule_name` (string, required)
  - `severity` (`PolicySeverity`, required)
  - `user_remediation_guidance` (string, required): Additional remediation guidance that can be added to the rule’s predefined guidance.
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities

## The PolicyPostRequestDataV2 object

Schemas:
- `EvaluationMode` (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
  - (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
- `EvaluationStage` (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
  - (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
- `PolicyPostRequestDataV2` (object): The schema of a created policy
  - The schema of a created policy
  - `action` (`PolicyAction`, required)
  - `assetGroups` (array of string, required)
  - `assetGroupsIDs` (array of integer, required)
  - `assetScope` (string byte, required)
  - `condition` (string byte, required)
  - `createdBy` (string, required)
  - `description` (string, required)
  - `disabled` (boolean, required)
  - `evaluationModes` (array of `EvaluationMode`, required)
  - `evaluationStage` (`EvaluationStage`, required)
  - `exception` (string byte, required)
  - `gracePeriod` (string, required): Grace period duration string in days
  - `missingInformationAction` (`PolicyAction`)
  - `name` (string, required)
  - `policyRules` (array of `PolicyRulePostRequestData`, required): Array of policy_rule objects related to the policy
  - `remediationGuidance` (string, required)
  - `severity` (`PolicySeverity`, required)
  - `type` (`PolicyType`, required)
  - `unifiedPolicyId` (string)
  - `usingSystemAssetGroups` (boolean, required)
- `PolicyRulePostRequestData` (object): The schema of policy_rule object
  - The schema of policy_rule object
  - `action` (`PolicyAction`, required)
  - `rule_id` (string, required)
  - `severity` (`PolicySeverity`, required)
  - `user_remediation_guidance` (string, required)
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
- `PolicyType` (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
  - (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types

## The PolicyRulePostRequestData object

Schemas:
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
- `PolicyRulePostRequestData` (object): The schema of policy_rule object
  - The schema of policy_rule object
  - `action` (`PolicyAction`, required)
  - `rule_id` (string, required)
  - `severity` (`PolicySeverity`, required)
  - `user_remediation_guidance` (string, required)
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities

## The PolicyPutRequestDataV2 object

Schemas:
- `EvaluationMode` (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
  - (string, enum: PERIODIC, CONTINUOUS, ): One of the supported evaluation modes
- `EvaluationStage` (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
  - (string, enum: CI, RUNTIME, DEPLOY, ): One of the supported evaluation stages
- `PolicyAction` (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
  - (string, enum: ISSUE, PREVENT, ): One of the supported policy actions
- `PolicyPutRequestDataV2` (object): The schema of a created policy
  - The schema of a created policy
  - `action` (`PolicyAction`, required)
  - `assetGroups` (array of string, required)
  - `assetGroupsIDs` (array of integer, required)
  - `assetScope` (string byte, required)
  - `condition` (string byte, required)
  - `createdBy` (string)
  - `description` (string, required)
  - `disabled` (boolean, required)
  - `evaluationModes` (array of `EvaluationMode`, required)
  - `evaluationStage` (`EvaluationStage`, required)
  - `exception` (string byte, required)
  - `gracePeriod` (string, required): Grace period duration string in days
  - `id` (string, required)
  - `missingInformationAction` (`PolicyAction`)
  - `name` (string, required)
  - `policyRules` (array of `PolicyRulePostRequestData`, required): Array of policy_rule objects related to the policy
  - `remediationGuidance` (string, required)
  - `severity` (`PolicySeverity`, required)
  - `type` (`PolicyType`, required)
  - `unifiedPolicyId` (string)
  - `usingSystemAssetGroups` (boolean, required)
- `PolicyRulePostRequestData` (object): The schema of policy_rule object
  - The schema of policy_rule object
  - `action` (`PolicyAction`, required)
  - `rule_id` (string, required)
  - `severity` (`PolicySeverity`, required)
  - `user_remediation_guidance` (string, required)
- `PolicySeverity` (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
  - (string, enum: LOW, MEDIUM, HIGH, CRITICAL, ): One of the supported policy severities
- `PolicyType` (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types
  - (string, enum: COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES): One of the supported policy types

## The SBOM object

Schemas:
- `Component` (object): A software component listed in a CycloneDX SBOM.
  - A software component listed in a CycloneDX SBOM.
  - `author` (string): The organization/author of the component.
  - `bom-ref` (string): The reference ID for a component within the SBOM file.
  - `licenses` (array of `LicenseComponent`)
  - `name` (string): The name of the component.
  - `properties` (array of `Property`): Additional data associated with the component.
  - `purl` (string): The component's PURL if it is a package.
  - `type` (string): The type of the component.
  - `version` (string): The version of the component.
- `CycloneDX14` (object): An SBOM document in CycloneDX 1.4 format.
  - An SBOM document in CycloneDX 1.4 format.
  - `bomFormat` (string): The format of the SBOM.
  - `components` (array of `Component`): The components of the SBOM.
  - `metadata` (`Metadata`)
  - `serialNumber` (string): A unique identifier of the SBOM.
  - `specVersion` (string): The specification version of the SBOM.
  - `version` (integer): The version of the SBOM.
  - `xmlns` (string): The XML namespace.
- `LicenseComponent` (object): A license that applies to a component.
  - A license that applies to a component.
  - `license` (object): The license of the component.
    - allOf:
      - `LicenseEntry`
    - (object): The license of the component.
- `LicenseEntry` (object): License details for a component.
  - License details for a component.
  - `id` (string): The license ID of the component.
  - `name` (string): The license name of the component.
- `Metadata` (object): Metadata about a CycloneDX SBOM.
  - Metadata about a CycloneDX SBOM.
  - `authors` (array of `MetadataAuthor`): Entities responsible for creating the SBOM.
  - `component` (): The entity for which the SBOM file was generated.
    - allOf:
      - `Component`
    - (): The entity for which the SBOM file was generated.
  - `timestamp` (string date-time): The creation time of the SBOM.
- `MetadataAuthor` (object): An author of a CycloneDX SBOM.
  - An author of a CycloneDX SBOM.
  - `name` (string): The name of the author that generated the BOM file.
- `Property` (object): A name-value property of a component.
  - A name-value property of a component.
  - `name` (string): The name of the property.
  - `value` (string): The value of the property.
- `SBOM` (): An SBOM document. The structure depends on the requested `output_format`.
  - oneOf:
    - `CycloneDX14`
    - `SPDX23Document`
    - `SPDX30Document`
  - (): An SBOM document. The structure depends on the requested `output_format`.
- `SPDX23Annotation` (object): An annotation on an SPDX 2.3 package.
  - An annotation on an SPDX 2.3 package.
  - `annotationDate` (string): The date of the annotation.
  - `annotationType` (string): The type of annotation (e.g. OTHER).
  - `annotator` (string): The annotator (e.g. Tool name).
  - `comment` (string): The annotation comment.
- `SPDX23CreationInfo` (object): Creation metadata for the SPDX 2.3 document.
  - Creation metadata for the SPDX 2.3 document.
  - `created` (string, required): The date and time the SPDX document was created (ISO 8601).
  - `creators` (array of string, required): Identifies who or what created the SPDX document.
- `SPDX23Document` (object): An SPDX 2.3 document following the SPDX specification.
  - An SPDX 2.3 document following the SPDX specification.
  - `SPDXID` (string, required): The unique SPDX identifier for this document element.
  - `creationInfo` (`SPDX23CreationInfo`, required)
  - `dataLicense` (string, required): The data license for the SPDX document (always CC0-1.0).
  - `documentNamespace` (string, required): A unique URI for this SPDX document.
  - `name` (string, required): The name of this SPDX document.
  - `packages` (array of `SPDX23Package`): The list of packages described in this document.
  - `relationships` (array of `SPDX23Relationship`): The relationships between SPDX elements.
  - `spdxVersion` (string, required): The SPDX specification version (e.g. SPDX-2.3).
- `SPDX23ExternalRef` (object): An external reference for an SPDX 2.3 package.
  - An external reference for an SPDX 2.3 package.
  - `referenceCategory` (string, required): The category of the external reference (e.g. PACKAGE-MANAGER).
  - `referenceLocator` (string, required): The unique string identifying the external reference.
  - `referenceType` (string, required): The type of the external reference (e.g. purl).
- `SPDX23Package` (object): An SPDX 2.3 package element.
  - An SPDX 2.3 package element.
  - `SPDXID` (string, required): The unique identifier for this package within the document.
  - `annotations` (array of `SPDX23Annotation`): Annotations on the package.
  - `copyrightText` (string, required): The copyright holder of the package.
  - `downloadLocation` (string, required): The download URL or PURL for the package.
  - `externalRefs` (array of `SPDX23ExternalRef`): References to external sources of additional information.
  - `filesAnalyzed` (boolean): Whether the file content of this package has been analyzed.
  - `licenseConcluded` (string): The license the SPDX document creator has concluded as governing the package.
  - `licenseDeclared` (string): The license identified in the package itself.
  - `name` (string, required): The full name of the package.
  - `primaryPackagePurpose` (string): The primary purpose of the package (e.g. LIBRARY, APPLICATION, CONTAINER).
  - `supplier` (string): The actual distribution source for the package.
  - `versionInfo` (string): The version of the package.
- `SPDX23Relationship` (object): A relationship between two SPDX 2.3 elements.
  - A relationship between two SPDX 2.3 elements.
  - `relatedSpdxElement` (string, required): The SPDX identifier of the element on the right side.
  - `relationshipType` (string, required): The type of relationship (e.g. DESCRIBES, GENERATED_FROM).
  - `spdxElementId` (string, required): The SPDX identifier of the element on the left side.
- `SPDX30Document` (): An SPDX 3.0 document. JSON serialization uses JSON-LD format (SPDX30JsonLdDocument). XML serialization uses RDF/XML format (SPDX30RdfXmlDocument).
  - oneOf:
    - `SPDX30JsonLdDocument`
    - `SPDX30RdfXmlDocument`
  - (): An SPDX 3.0 document. JSON serialization uses JSON-LD format (SPDX30JsonLdDocument). XML serialization uses RDF/XML format (SPDX30RdfXmlDocument).
- `SPDX30ExternalIdentifier` (object): An external identifier for an SPDX 3.0 element.
  - An external identifier for an SPDX 3.0 element.
  - `externalIdentifierType` (string, required): The type of external identifier (e.g. packageUrl).
  - `identifier` (string, required): The identifier value.
  - `type` (string, required): Always ExternalIdentifier.
- `SPDX30GraphElement` (object): A generic SPDX 3.0 graph element. The type field determines the element kind.
  - A generic SPDX 3.0 graph element. The type field determines the element kind.
  - `@id` (string): The blank node identifier (used by CreationInfo).
  - `created` (string): The creation timestamp.
  - `createdBy` (array of string): References to agents that created this element.
  - `createdUsing` (array of string): References to tools used to create this element.
  - `creationInfo` (string): Reference to the creation info element.
  - `dataLicense` (string): The data license for the document.
  - `element` (array of string): References to all elements in the document.
  - `externalIdentifier` (array of `SPDX30ExternalIdentifier`): External identifiers for the element.
  - `from` (string): The source element of the relationship.
  - `name` (string): The name of the element.
  - `namespaceMap` (array of `SPDX30NamespaceMap`): Namespace mappings for the document.
  - `relationshipType` (string): The type of relationship.
  - `rootElement` (array of string): References to root elements of the document.
  - `simplelicensing_licenseText` (string): The license text for a listed license.
  - `software_copyrightText` (string): The copyright text of the software package.
  - `software_downloadLocation` (string): The download location of the software package.
  - `software_packageUrl` (string): The Package URL (purl) of the software package.
  - `software_packageVersion` (string): The version of the software package.
  - `software_primaryPurpose` (string): The primary purpose of the software package.
  - `spdxId` (string): The SPDX identifier for this element.
  - `specVersion` (string): The SPDX specification version.
  - `suppliedBy` (string): Reference to the supplier agent.
  - `to` (array of string): The target elements of the relationship.
  - `type` (string): The SPDX 3.0 element type (e.g. CreationInfo, software_Package, Relationship, SpdxDocument).
- `SPDX30JsonLdDocument` (object): An SPDX 3.0 document in JSON-LD serialization with @context and @graph.
  - An SPDX 3.0 document in JSON-LD serialization with @context and @graph.
  - `@context` (string, required): The JSON-LD context URI.
  - `@graph` (array of `SPDX30GraphElement`, required): The graph of SPDX 3.0 elements.
- `SPDX30NamespaceMap` (object): A namespace mapping for an SPDX 3.0 document.
  - A namespace mapping for an SPDX 3.0 document.
  - `namespace` (string): The namespace URI.
  - `prefix` (string): The namespace prefix.
  - `type` (string): Always NamespaceMap.
- `SPDX30RdfDescription` (object): An RDF Description element representing an SPDX 3.0 graph node. Identified by rdf:about (URI) or rdf:nodeID (blank node). Contains rdf:type to indicate the SPDX element type, and namespaced child elements for properties.
  - An RDF Description element representing an SPDX 3.0 graph node. Identified by rdf:about (URI) or rdf:nodeID (blank node). Contains rdf:type to indicate the SPDX element type, and namespaced child elements for properties.
  - `about` (string): The URI identifier for this element (e.g. urn:spdx:pkg-openssl-0).
  - `copyrightText` (string): The copyright text of the software package.
  - `created` (string): The creation timestamp.
  - `createdBy` (string): Reference to the creator agent.
  - `createdUsing` (string): Reference to the tool used for creation.
  - `creationInfo` (string): Reference to the creation info element.
  - `dataLicense` (string): The data license for the document.
  - `downloadLocation` (string): The download location of the software package.
  - `element` (array of string): References to elements in the document.
  - `externalIdentifierType` (string): The type of external identifier.
  - `from` (string): The source element of a relationship.
  - `identifier` (string): The identifier value.
  - `licenseText` (string): The license text for a listed license.
  - `name` (string): The name of the element.
  - `nodeID` (string): The blank node identifier (e.g. creationInfo).
  - `packageUrl` (string): The Package URL (purl) of the software package.
  - `packageVersion` (string): The version of the software package.
  - `primaryPurpose` (string): The primary purpose of the software package.
  - `relationshipType` (string): The type of relationship.
  - `rootElement` (string): Reference to the root element.
  - `specVersion` (string): The SPDX specification version.
  - `suppliedBy` (string): Reference to the supplier agent.
  - `to` (string): The target element of a relationship.
  - `type` (`SPDX30RdfType`)
- `SPDX30RdfType` (object): RDF type element indicating the SPDX element type.
  - RDF type element indicating the SPDX element type.
  - `resource` (string): The IRI of the SPDX type (e.g. https://spdx.org/rdf/3.0.1/terms/Core/CreationInfo, https://spdx.org/rdf/3.0.1/terms/Software/Package, https://spdx.org/rdf/3.0.1/terms/Core/Relationship).
- `SPDX30RdfXmlDocument` (object): SPDX 3.0 document in RDF/XML serialization. The root element is rdf:RDF containing rdf:Description elements. Each Description represents an SPDX element (CreationInfo, SoftwareAgent, Tool, SpdxDocument, software_Package, Relationship, etc.) identified by rdf:about or rdf:nodeID attributes. Child elements use SPDX namespaces (ns1=Core, ns2=Software, ns3=SimpleLicensing).
  - SPDX 3.0 document in RDF/XML serialization. The root element is rdf:RDF containing rdf:Description elements. Each Description represents an SPDX element (CreationInfo, SoftwareAgent, Tool, SpdxDocument, software_Package, Relationship, etc.) identified by rdf:about or rdf:nodeID attributes. Child elements use SPDX namespaces (ns1=Core, ns2=Software, ns3=SimpleLicensing).
  - `descriptions` (array of `SPDX30RdfDescription`): The RDF Description elements representing SPDX 3.0 graph nodes.

## The SBOMFormat object

Schemas:
- `SBOMFormat` (string, default `xml`, enum: json, xml): The serialization format of the SBOM document.
  - (string, default `xml`, enum: json, xml): The serialization format of the SBOM document.

## The SBOMOutputFormat object

Schemas:
- `SBOMOutputFormat` (string, default `cyclonedx1.4`, enum: cyclonedx1.4, spdx2.3, spdx3.0): The SBOM standard and version.
  - (string, default `cyclonedx1.4`, enum: cyclonedx1.4, spdx2.3, spdx3.0): The SBOM standard and version.

## The SBOMFields object

Schemas:
- `SBOMFields` (array of string, items enum: name, type, version, author, license, purl, sourcePackage, binaries, isRootVolume, volumeName, volumeFilePath): Component fields to include in the SBOM.
  - (array of string, items enum: name, type, version, author, license, purl, sourcePackage, binaries, isRootVolume, volumeName, volumeFilePath): Component fields to include in the SBOM.

## The SBOMErrorResponse object

Schemas:
- `SBOMError` (object): Error response schema for a public API endpoint
  - Error response schema for a public API endpoint
  - `code` (`SBOMStatusCode`, required)
  - `message` (string, required): The error message
- `SBOMErrorResponse` (object): Error response schema for a public API endpoint
  - Error response schema for a public API endpoint
  - `error` (`SBOMError`, required)
  - `metadata` (object, required): Error metadata
- `SBOMStatusCode` (string, enum: SUCCESS, BAD_REQUEST, INTERNAL_ERROR, ASSET_ID_NOT_FOUND): The public API response status code (internal, not like the HTTP status code)
  - (string, enum: SUCCESS, BAD_REQUEST, INTERNAL_ERROR, ASSET_ID_NOT_FOUND): The public API response status code (internal, not like the HTTP status code)

## The SBOMError object

Schemas:
- `SBOMError` (object): Error response schema for a public API endpoint
  - Error response schema for a public API endpoint
  - `code` (`SBOMStatusCode`, required)
  - `message` (string, required): The error message
- `SBOMStatusCode` (string, enum: SUCCESS, BAD_REQUEST, INTERNAL_ERROR, ASSET_ID_NOT_FOUND): The public API response status code (internal, not like the HTTP status code)
  - (string, enum: SUCCESS, BAD_REQUEST, INTERNAL_ERROR, ASSET_ID_NOT_FOUND): The public API response status code (internal, not like the HTTP status code)

## The SBOMStatusCode object

Schemas:
- `SBOMStatusCode` (string, enum: SUCCESS, BAD_REQUEST, INTERNAL_ERROR, ASSET_ID_NOT_FOUND): The public API response status code (internal, not like the HTTP status code)
  - (string, enum: SUCCESS, BAD_REQUEST, INTERNAL_ERROR, ASSET_ID_NOT_FOUND): The public API response status code (internal, not like the HTTP status code)

## The CycloneDX14 object

Schemas:
- `Component` (object): A software component listed in a CycloneDX SBOM.
  - A software component listed in a CycloneDX SBOM.
  - `author` (string): The organization/author of the component.
  - `bom-ref` (string): The reference ID for a component within the SBOM file.
  - `licenses` (array of `LicenseComponent`)
  - `name` (string): The name of the component.
  - `properties` (array of `Property`): Additional data associated with the component.
  - `purl` (string): The component's PURL if it is a package.
  - `type` (string): The type of the component.
  - `version` (string): The version of the component.
- `CycloneDX14` (object): An SBOM document in CycloneDX 1.4 format.
  - An SBOM document in CycloneDX 1.4 format.
  - `bomFormat` (string): The format of the SBOM.
  - `components` (array of `Component`): The components of the SBOM.
  - `metadata` (`Metadata`)
  - `serialNumber` (string): A unique identifier of the SBOM.
  - `specVersion` (string): The specification version of the SBOM.
  - `version` (integer): The version of the SBOM.
  - `xmlns` (string): The XML namespace.
- `LicenseComponent` (object): A license that applies to a component.
  - A license that applies to a component.
  - `license` (object): The license of the component.
    - allOf:
      - `LicenseEntry`
    - (object): The license of the component.
- `LicenseEntry` (object): License details for a component.
  - License details for a component.
  - `id` (string): The license ID of the component.
  - `name` (string): The license name of the component.
- `Metadata` (object): Metadata about a CycloneDX SBOM.
  - Metadata about a CycloneDX SBOM.
  - `authors` (array of `MetadataAuthor`): Entities responsible for creating the SBOM.
  - `component` (): The entity for which the SBOM file was generated.
    - allOf:
      - `Component`
    - (): The entity for which the SBOM file was generated.
  - `timestamp` (string date-time): The creation time of the SBOM.
- `MetadataAuthor` (object): An author of a CycloneDX SBOM.
  - An author of a CycloneDX SBOM.
  - `name` (string): The name of the author that generated the BOM file.
- `Property` (object): A name-value property of a component.
  - A name-value property of a component.
  - `name` (string): The name of the property.
  - `value` (string): The value of the property.

## The SPDX23Document object

Schemas:
- `SPDX23Annotation` (object): An annotation on an SPDX 2.3 package.
  - An annotation on an SPDX 2.3 package.
  - `annotationDate` (string): The date of the annotation.
  - `annotationType` (string): The type of annotation (e.g. OTHER).
  - `annotator` (string): The annotator (e.g. Tool name).
  - `comment` (string): The annotation comment.
- `SPDX23CreationInfo` (object): Creation metadata for the SPDX 2.3 document.
  - Creation metadata for the SPDX 2.3 document.
  - `created` (string, required): The date and time the SPDX document was created (ISO 8601).
  - `creators` (array of string, required): Identifies who or what created the SPDX document.
- `SPDX23Document` (object): An SPDX 2.3 document following the SPDX specification.
  - An SPDX 2.3 document following the SPDX specification.
  - `SPDXID` (string, required): The unique SPDX identifier for this document element.
  - `creationInfo` (`SPDX23CreationInfo`, required)
  - `dataLicense` (string, required): The data license for the SPDX document (always CC0-1.0).
  - `documentNamespace` (string, required): A unique URI for this SPDX document.
  - `name` (string, required): The name of this SPDX document.
  - `packages` (array of `SPDX23Package`): The list of packages described in this document.
  - `relationships` (array of `SPDX23Relationship`): The relationships between SPDX elements.
  - `spdxVersion` (string, required): The SPDX specification version (e.g. SPDX-2.3).
- `SPDX23ExternalRef` (object): An external reference for an SPDX 2.3 package.
  - An external reference for an SPDX 2.3 package.
  - `referenceCategory` (string, required): The category of the external reference (e.g. PACKAGE-MANAGER).
  - `referenceLocator` (string, required): The unique string identifying the external reference.
  - `referenceType` (string, required): The type of the external reference (e.g. purl).
- `SPDX23Package` (object): An SPDX 2.3 package element.
  - An SPDX 2.3 package element.
  - `SPDXID` (string, required): The unique identifier for this package within the document.
  - `annotations` (array of `SPDX23Annotation`): Annotations on the package.
  - `copyrightText` (string, required): The copyright holder of the package.
  - `downloadLocation` (string, required): The download URL or PURL for the package.
  - `externalRefs` (array of `SPDX23ExternalRef`): References to external sources of additional information.
  - `filesAnalyzed` (boolean): Whether the file content of this package has been analyzed.
  - `licenseConcluded` (string): The license the SPDX document creator has concluded as governing the package.
  - `licenseDeclared` (string): The license identified in the package itself.
  - `name` (string, required): The full name of the package.
  - `primaryPackagePurpose` (string): The primary purpose of the package (e.g. LIBRARY, APPLICATION, CONTAINER).
  - `supplier` (string): The actual distribution source for the package.
  - `versionInfo` (string): The version of the package.
- `SPDX23Relationship` (object): A relationship between two SPDX 2.3 elements.
  - A relationship between two SPDX 2.3 elements.
  - `relatedSpdxElement` (string, required): The SPDX identifier of the element on the right side.
  - `relationshipType` (string, required): The type of relationship (e.g. DESCRIBES, GENERATED_FROM).
  - `spdxElementId` (string, required): The SPDX identifier of the element on the left side.

## The SPDX30Document object

Schemas:
- `SPDX30Document` (): An SPDX 3.0 document. JSON serialization uses JSON-LD format (SPDX30JsonLdDocument). XML serialization uses RDF/XML format (SPDX30RdfXmlDocument).
  - oneOf:
    - `SPDX30JsonLdDocument`
    - `SPDX30RdfXmlDocument`
  - (): An SPDX 3.0 document. JSON serialization uses JSON-LD format (SPDX30JsonLdDocument). XML serialization uses RDF/XML format (SPDX30RdfXmlDocument).
- `SPDX30ExternalIdentifier` (object): An external identifier for an SPDX 3.0 element.
  - An external identifier for an SPDX 3.0 element.
  - `externalIdentifierType` (string, required): The type of external identifier (e.g. packageUrl).
  - `identifier` (string, required): The identifier value.
  - `type` (string, required): Always ExternalIdentifier.
- `SPDX30GraphElement` (object): A generic SPDX 3.0 graph element. The type field determines the element kind.
  - A generic SPDX 3.0 graph element. The type field determines the element kind.
  - `@id` (string): The blank node identifier (used by CreationInfo).
  - `created` (string): The creation timestamp.
  - `createdBy` (array of string): References to agents that created this element.
  - `createdUsing` (array of string): References to tools used to create this element.
  - `creationInfo` (string): Reference to the creation info element.
  - `dataLicense` (string): The data license for the document.
  - `element` (array of string): References to all elements in the document.
  - `externalIdentifier` (array of `SPDX30ExternalIdentifier`): External identifiers for the element.
  - `from` (string): The source element of the relationship.
  - `name` (string): The name of the element.
  - `namespaceMap` (array of `SPDX30NamespaceMap`): Namespace mappings for the document.
  - `relationshipType` (string): The type of relationship.
  - `rootElement` (array of string): References to root elements of the document.
  - `simplelicensing_licenseText` (string): The license text for a listed license.
  - `software_copyrightText` (string): The copyright text of the software package.
  - `software_downloadLocation` (string): The download location of the software package.
  - `software_packageUrl` (string): The Package URL (purl) of the software package.
  - `software_packageVersion` (string): The version of the software package.
  - `software_primaryPurpose` (string): The primary purpose of the software package.
  - `spdxId` (string): The SPDX identifier for this element.
  - `specVersion` (string): The SPDX specification version.
  - `suppliedBy` (string): Reference to the supplier agent.
  - `to` (array of string): The target elements of the relationship.
  - `type` (string): The SPDX 3.0 element type (e.g. CreationInfo, software_Package, Relationship, SpdxDocument).
- `SPDX30JsonLdDocument` (object): An SPDX 3.0 document in JSON-LD serialization with @context and @graph.
  - An SPDX 3.0 document in JSON-LD serialization with @context and @graph.
  - `@context` (string, required): The JSON-LD context URI.
  - `@graph` (array of `SPDX30GraphElement`, required): The graph of SPDX 3.0 elements.
- `SPDX30NamespaceMap` (object): A namespace mapping for an SPDX 3.0 document.
  - A namespace mapping for an SPDX 3.0 document.
  - `namespace` (string): The namespace URI.
  - `prefix` (string): The namespace prefix.
  - `type` (string): Always NamespaceMap.
- `SPDX30RdfDescription` (object): An RDF Description element representing an SPDX 3.0 graph node. Identified by rdf:about (URI) or rdf:nodeID (blank node). Contains rdf:type to indicate the SPDX element type, and namespaced child elements for properties.
  - An RDF Description element representing an SPDX 3.0 graph node. Identified by rdf:about (URI) or rdf:nodeID (blank node). Contains rdf:type to indicate the SPDX element type, and namespaced child elements for properties.
  - `about` (string): The URI identifier for this element (e.g. urn:spdx:pkg-openssl-0).
  - `copyrightText` (string): The copyright text of the software package.
  - `created` (string): The creation timestamp.
  - `createdBy` (string): Reference to the creator agent.
  - `createdUsing` (string): Reference to the tool used for creation.
  - `creationInfo` (string): Reference to the creation info element.
  - `dataLicense` (string): The data license for the document.
  - `downloadLocation` (string): The download location of the software package.
  - `element` (array of string): References to elements in the document.
  - `externalIdentifierType` (string): The type of external identifier.
  - `from` (string): The source element of a relationship.
  - `identifier` (string): The identifier value.
  - `licenseText` (string): The license text for a listed license.
  - `name` (string): The name of the element.
  - `nodeID` (string): The blank node identifier (e.g. creationInfo).
  - `packageUrl` (string): The Package URL (purl) of the software package.
  - `packageVersion` (string): The version of the software package.
  - `primaryPurpose` (string): The primary purpose of the software package.
  - `relationshipType` (string): The type of relationship.
  - `rootElement` (string): Reference to the root element.
  - `specVersion` (string): The SPDX specification version.
  - `suppliedBy` (string): Reference to the supplier agent.
  - `to` (string): The target element of a relationship.
  - `type` (`SPDX30RdfType`)
- `SPDX30RdfType` (object): RDF type element indicating the SPDX element type.
  - RDF type element indicating the SPDX element type.
  - `resource` (string): The IRI of the SPDX type (e.g. https://spdx.org/rdf/3.0.1/terms/Core/CreationInfo, https://spdx.org/rdf/3.0.1/terms/Software/Package, https://spdx.org/rdf/3.0.1/terms/Core/Relationship).
- `SPDX30RdfXmlDocument` (object): SPDX 3.0 document in RDF/XML serialization. The root element is rdf:RDF containing rdf:Description elements. Each Description represents an SPDX element (CreationInfo, SoftwareAgent, Tool, SpdxDocument, software_Package, Relationship, etc.) identified by rdf:about or rdf:nodeID attributes. Child elements use SPDX namespaces (ns1=Core, ns2=Software, ns3=SimpleLicensing).
  - SPDX 3.0 document in RDF/XML serialization. The root element is rdf:RDF containing rdf:Description elements. Each Description represents an SPDX element (CreationInfo, SoftwareAgent, Tool, SpdxDocument, software_Package, Relationship, etc.) identified by rdf:about or rdf:nodeID attributes. Child elements use SPDX namespaces (ns1=Core, ns2=Software, ns3=SimpleLicensing).
  - `descriptions` (array of `SPDX30RdfDescription`): The RDF Description elements representing SPDX 3.0 graph nodes.

## The SPDX30JsonLdDocument object

Schemas:
- `SPDX30ExternalIdentifier` (object): An external identifier for an SPDX 3.0 element.
  - An external identifier for an SPDX 3.0 element.
  - `externalIdentifierType` (string, required): The type of external identifier (e.g. packageUrl).
  - `identifier` (string, required): The identifier value.
  - `type` (string, required): Always ExternalIdentifier.
- `SPDX30GraphElement` (object): A generic SPDX 3.0 graph element. The type field determines the element kind.
  - A generic SPDX 3.0 graph element. The type field determines the element kind.
  - `@id` (string): The blank node identifier (used by CreationInfo).
  - `created` (string): The creation timestamp.
  - `createdBy` (array of string): References to agents that created this element.
  - `createdUsing` (array of string): References to tools used to create this element.
  - `creationInfo` (string): Reference to the creation info element.
  - `dataLicense` (string): The data license for the document.
  - `element` (array of string): References to all elements in the document.
  - `externalIdentifier` (array of `SPDX30ExternalIdentifier`): External identifiers for the element.
  - `from` (string): The source element of the relationship.
  - `name` (string): The name of the element.
  - `namespaceMap` (array of `SPDX30NamespaceMap`): Namespace mappings for the document.
  - `relationshipType` (string): The type of relationship.
  - `rootElement` (array of string): References to root elements of the document.
  - `simplelicensing_licenseText` (string): The license text for a listed license.
  - `software_copyrightText` (string): The copyright text of the software package.
  - `software_downloadLocation` (string): The download location of the software package.
  - `software_packageUrl` (string): The Package URL (purl) of the software package.
  - `software_packageVersion` (string): The version of the software package.
  - `software_primaryPurpose` (string): The primary purpose of the software package.
  - `spdxId` (string): The SPDX identifier for this element.
  - `specVersion` (string): The SPDX specification version.
  - `suppliedBy` (string): Reference to the supplier agent.
  - `to` (array of string): The target elements of the relationship.
  - `type` (string): The SPDX 3.0 element type (e.g. CreationInfo, software_Package, Relationship, SpdxDocument).
- `SPDX30JsonLdDocument` (object): An SPDX 3.0 document in JSON-LD serialization with @context and @graph.
  - An SPDX 3.0 document in JSON-LD serialization with @context and @graph.
  - `@context` (string, required): The JSON-LD context URI.
  - `@graph` (array of `SPDX30GraphElement`, required): The graph of SPDX 3.0 elements.
- `SPDX30NamespaceMap` (object): A namespace mapping for an SPDX 3.0 document.
  - A namespace mapping for an SPDX 3.0 document.
  - `namespace` (string): The namespace URI.
  - `prefix` (string): The namespace prefix.
  - `type` (string): Always NamespaceMap.

## The SPDX30RdfXmlDocument object

Schemas:
- `SPDX30RdfDescription` (object): An RDF Description element representing an SPDX 3.0 graph node. Identified by rdf:about (URI) or rdf:nodeID (blank node). Contains rdf:type to indicate the SPDX element type, and namespaced child elements for properties.
  - An RDF Description element representing an SPDX 3.0 graph node. Identified by rdf:about (URI) or rdf:nodeID (blank node). Contains rdf:type to indicate the SPDX element type, and namespaced child elements for properties.
  - `about` (string): The URI identifier for this element (e.g. urn:spdx:pkg-openssl-0).
  - `copyrightText` (string): The copyright text of the software package.
  - `created` (string): The creation timestamp.
  - `createdBy` (string): Reference to the creator agent.
  - `createdUsing` (string): Reference to the tool used for creation.
  - `creationInfo` (string): Reference to the creation info element.
  - `dataLicense` (string): The data license for the document.
  - `downloadLocation` (string): The download location of the software package.
  - `element` (array of string): References to elements in the document.
  - `externalIdentifierType` (string): The type of external identifier.
  - `from` (string): The source element of a relationship.
  - `identifier` (string): The identifier value.
  - `licenseText` (string): The license text for a listed license.
  - `name` (string): The name of the element.
  - `nodeID` (string): The blank node identifier (e.g. creationInfo).
  - `packageUrl` (string): The Package URL (purl) of the software package.
  - `packageVersion` (string): The version of the software package.
  - `primaryPurpose` (string): The primary purpose of the software package.
  - `relationshipType` (string): The type of relationship.
  - `rootElement` (string): Reference to the root element.
  - `specVersion` (string): The SPDX specification version.
  - `suppliedBy` (string): Reference to the supplier agent.
  - `to` (string): The target element of a relationship.
  - `type` (`SPDX30RdfType`)
- `SPDX30RdfType` (object): RDF type element indicating the SPDX element type.
  - RDF type element indicating the SPDX element type.
  - `resource` (string): The IRI of the SPDX type (e.g. https://spdx.org/rdf/3.0.1/terms/Core/CreationInfo, https://spdx.org/rdf/3.0.1/terms/Software/Package, https://spdx.org/rdf/3.0.1/terms/Core/Relationship).
- `SPDX30RdfXmlDocument` (object): SPDX 3.0 document in RDF/XML serialization. The root element is rdf:RDF containing rdf:Description elements. Each Description represents an SPDX element (CreationInfo, SoftwareAgent, Tool, SpdxDocument, software_Package, Relationship, etc.) identified by rdf:about or rdf:nodeID attributes. Child elements use SPDX namespaces (ns1=Core, ns2=Software, ns3=SimpleLicensing).
  - SPDX 3.0 document in RDF/XML serialization. The root element is rdf:RDF containing rdf:Description elements. Each Description represents an SPDX element (CreationInfo, SoftwareAgent, Tool, SpdxDocument, software_Package, Relationship, etc.) identified by rdf:about or rdf:nodeID attributes. Child elements use SPDX namespaces (ns1=Core, ns2=Software, ns3=SimpleLicensing).
  - `descriptions` (array of `SPDX30RdfDescription`): The RDF Description elements representing SPDX 3.0 graph nodes.

## The SPDX30RdfDescription object

Schemas:
- `SPDX30RdfDescription` (object): An RDF Description element representing an SPDX 3.0 graph node. Identified by rdf:about (URI) or rdf:nodeID (blank node). Contains rdf:type to indicate the SPDX element type, and namespaced child elements for properties.
  - An RDF Description element representing an SPDX 3.0 graph node. Identified by rdf:about (URI) or rdf:nodeID (blank node). Contains rdf:type to indicate the SPDX element type, and namespaced child elements for properties.
  - `about` (string): The URI identifier for this element (e.g. urn:spdx:pkg-openssl-0).
  - `copyrightText` (string): The copyright text of the software package.
  - `created` (string): The creation timestamp.
  - `createdBy` (string): Reference to the creator agent.
  - `createdUsing` (string): Reference to the tool used for creation.
  - `creationInfo` (string): Reference to the creation info element.
  - `dataLicense` (string): The data license for the document.
  - `downloadLocation` (string): The download location of the software package.
  - `element` (array of string): References to elements in the document.
  - `externalIdentifierType` (string): The type of external identifier.
  - `from` (string): The source element of a relationship.
  - `identifier` (string): The identifier value.
  - `licenseText` (string): The license text for a listed license.
  - `name` (string): The name of the element.
  - `nodeID` (string): The blank node identifier (e.g. creationInfo).
  - `packageUrl` (string): The Package URL (purl) of the software package.
  - `packageVersion` (string): The version of the software package.
  - `primaryPurpose` (string): The primary purpose of the software package.
  - `relationshipType` (string): The type of relationship.
  - `rootElement` (string): Reference to the root element.
  - `specVersion` (string): The SPDX specification version.
  - `suppliedBy` (string): Reference to the supplier agent.
  - `to` (string): The target element of a relationship.
  - `type` (`SPDX30RdfType`)
- `SPDX30RdfType` (object): RDF type element indicating the SPDX element type.
  - RDF type element indicating the SPDX element type.
  - `resource` (string): The IRI of the SPDX type (e.g. https://spdx.org/rdf/3.0.1/terms/Core/CreationInfo, https://spdx.org/rdf/3.0.1/terms/Software/Package, https://spdx.org/rdf/3.0.1/terms/Core/Relationship).

## The SPDX30RdfType object

Schemas:
- `SPDX30RdfType` (object): RDF type element indicating the SPDX element type.
  - RDF type element indicating the SPDX element type.
  - `resource` (string): The IRI of the SPDX type (e.g. https://spdx.org/rdf/3.0.1/terms/Core/CreationInfo, https://spdx.org/rdf/3.0.1/terms/Software/Package, https://spdx.org/rdf/3.0.1/terms/Core/Relationship).

## The SPDX30GraphElement object

Schemas:
- `SPDX30ExternalIdentifier` (object): An external identifier for an SPDX 3.0 element.
  - An external identifier for an SPDX 3.0 element.
  - `externalIdentifierType` (string, required): The type of external identifier (e.g. packageUrl).
  - `identifier` (string, required): The identifier value.
  - `type` (string, required): Always ExternalIdentifier.
- `SPDX30GraphElement` (object): A generic SPDX 3.0 graph element. The type field determines the element kind.
  - A generic SPDX 3.0 graph element. The type field determines the element kind.
  - `@id` (string): The blank node identifier (used by CreationInfo).
  - `created` (string): The creation timestamp.
  - `createdBy` (array of string): References to agents that created this element.
  - `createdUsing` (array of string): References to tools used to create this element.
  - `creationInfo` (string): Reference to the creation info element.
  - `dataLicense` (string): The data license for the document.
  - `element` (array of string): References to all elements in the document.
  - `externalIdentifier` (array of `SPDX30ExternalIdentifier`): External identifiers for the element.
  - `from` (string): The source element of the relationship.
  - `name` (string): The name of the element.
  - `namespaceMap` (array of `SPDX30NamespaceMap`): Namespace mappings for the document.
  - `relationshipType` (string): The type of relationship.
  - `rootElement` (array of string): References to root elements of the document.
  - `simplelicensing_licenseText` (string): The license text for a listed license.
  - `software_copyrightText` (string): The copyright text of the software package.
  - `software_downloadLocation` (string): The download location of the software package.
  - `software_packageUrl` (string): The Package URL (purl) of the software package.
  - `software_packageVersion` (string): The version of the software package.
  - `software_primaryPurpose` (string): The primary purpose of the software package.
  - `spdxId` (string): The SPDX identifier for this element.
  - `specVersion` (string): The SPDX specification version.
  - `suppliedBy` (string): Reference to the supplier agent.
  - `to` (array of string): The target elements of the relationship.
  - `type` (string): The SPDX 3.0 element type (e.g. CreationInfo, software_Package, Relationship, SpdxDocument).
- `SPDX30NamespaceMap` (object): A namespace mapping for an SPDX 3.0 document.
  - A namespace mapping for an SPDX 3.0 document.
  - `namespace` (string): The namespace URI.
  - `prefix` (string): The namespace prefix.
  - `type` (string): Always NamespaceMap.

## The SPDX30ExternalIdentifier object

Schemas:
- `SPDX30ExternalIdentifier` (object): An external identifier for an SPDX 3.0 element.
  - An external identifier for an SPDX 3.0 element.
  - `externalIdentifierType` (string, required): The type of external identifier (e.g. packageUrl).
  - `identifier` (string, required): The identifier value.
  - `type` (string, required): Always ExternalIdentifier.

## The SPDX30NamespaceMap object

Schemas:
- `SPDX30NamespaceMap` (object): A namespace mapping for an SPDX 3.0 document.
  - A namespace mapping for an SPDX 3.0 document.
  - `namespace` (string): The namespace URI.
  - `prefix` (string): The namespace prefix.
  - `type` (string): Always NamespaceMap.

## The SPDX23CreationInfo object

Schemas:
- `SPDX23CreationInfo` (object): Creation metadata for the SPDX 2.3 document.
  - Creation metadata for the SPDX 2.3 document.
  - `created` (string, required): The date and time the SPDX document was created (ISO 8601).
  - `creators` (array of string, required): Identifies who or what created the SPDX document.

## The SPDX23Package object

Schemas:
- `SPDX23Annotation` (object): An annotation on an SPDX 2.3 package.
  - An annotation on an SPDX 2.3 package.
  - `annotationDate` (string): The date of the annotation.
  - `annotationType` (string): The type of annotation (e.g. OTHER).
  - `annotator` (string): The annotator (e.g. Tool name).
  - `comment` (string): The annotation comment.
- `SPDX23ExternalRef` (object): An external reference for an SPDX 2.3 package.
  - An external reference for an SPDX 2.3 package.
  - `referenceCategory` (string, required): The category of the external reference (e.g. PACKAGE-MANAGER).
  - `referenceLocator` (string, required): The unique string identifying the external reference.
  - `referenceType` (string, required): The type of the external reference (e.g. purl).
- `SPDX23Package` (object): An SPDX 2.3 package element.
  - An SPDX 2.3 package element.
  - `SPDXID` (string, required): The unique identifier for this package within the document.
  - `annotations` (array of `SPDX23Annotation`): Annotations on the package.
  - `copyrightText` (string, required): The copyright holder of the package.
  - `downloadLocation` (string, required): The download URL or PURL for the package.
  - `externalRefs` (array of `SPDX23ExternalRef`): References to external sources of additional information.
  - `filesAnalyzed` (boolean): Whether the file content of this package has been analyzed.
  - `licenseConcluded` (string): The license the SPDX document creator has concluded as governing the package.
  - `licenseDeclared` (string): The license identified in the package itself.
  - `name` (string, required): The full name of the package.
  - `primaryPackagePurpose` (string): The primary purpose of the package (e.g. LIBRARY, APPLICATION, CONTAINER).
  - `supplier` (string): The actual distribution source for the package.
  - `versionInfo` (string): The version of the package.

## The SPDX23Relationship object

Schemas:
- `SPDX23Relationship` (object): A relationship between two SPDX 2.3 elements.
  - A relationship between two SPDX 2.3 elements.
  - `relatedSpdxElement` (string, required): The SPDX identifier of the element on the right side.
  - `relationshipType` (string, required): The type of relationship (e.g. DESCRIBES, GENERATED_FROM).
  - `spdxElementId` (string, required): The SPDX identifier of the element on the left side.

## The SPDX23Annotation object

Schemas:
- `SPDX23Annotation` (object): An annotation on an SPDX 2.3 package.
  - An annotation on an SPDX 2.3 package.
  - `annotationDate` (string): The date of the annotation.
  - `annotationType` (string): The type of annotation (e.g. OTHER).
  - `annotator` (string): The annotator (e.g. Tool name).
  - `comment` (string): The annotation comment.

## The SPDX23ExternalRef object

Schemas:
- `SPDX23ExternalRef` (object): An external reference for an SPDX 2.3 package.
  - An external reference for an SPDX 2.3 package.
  - `referenceCategory` (string, required): The category of the external reference (e.g. PACKAGE-MANAGER).
  - `referenceLocator` (string, required): The unique string identifying the external reference.
  - `referenceType` (string, required): The type of the external reference (e.g. purl).

## The Component object

Schemas:
- `Component` (object): A software component listed in a CycloneDX SBOM.
  - A software component listed in a CycloneDX SBOM.
  - `author` (string): The organization/author of the component.
  - `bom-ref` (string): The reference ID for a component within the SBOM file.
  - `licenses` (array of `LicenseComponent`)
  - `name` (string): The name of the component.
  - `properties` (array of `Property`): Additional data associated with the component.
  - `purl` (string): The component's PURL if it is a package.
  - `type` (string): The type of the component.
  - `version` (string): The version of the component.
- `LicenseComponent` (object): A license that applies to a component.
  - A license that applies to a component.
  - `license` (object): The license of the component.
    - allOf:
      - `LicenseEntry`
    - (object): The license of the component.
- `LicenseEntry` (object): License details for a component.
  - License details for a component.
  - `id` (string): The license ID of the component.
  - `name` (string): The license name of the component.
- `Property` (object): A name-value property of a component.
  - A name-value property of a component.
  - `name` (string): The name of the property.
  - `value` (string): The value of the property.

## The Metadata object

Schemas:
- `Component` (object): A software component listed in a CycloneDX SBOM.
  - A software component listed in a CycloneDX SBOM.
  - `author` (string): The organization/author of the component.
  - `bom-ref` (string): The reference ID for a component within the SBOM file.
  - `licenses` (array of `LicenseComponent`)
  - `name` (string): The name of the component.
  - `properties` (array of `Property`): Additional data associated with the component.
  - `purl` (string): The component's PURL if it is a package.
  - `type` (string): The type of the component.
  - `version` (string): The version of the component.
- `LicenseComponent` (object): A license that applies to a component.
  - A license that applies to a component.
  - `license` (object): The license of the component.
    - allOf:
      - `LicenseEntry`
    - (object): The license of the component.
- `LicenseEntry` (object): License details for a component.
  - License details for a component.
  - `id` (string): The license ID of the component.
  - `name` (string): The license name of the component.
- `Metadata` (object): Metadata about a CycloneDX SBOM.
  - Metadata about a CycloneDX SBOM.
  - `authors` (array of `MetadataAuthor`): Entities responsible for creating the SBOM.
  - `component` (): The entity for which the SBOM file was generated.
    - allOf:
      - `Component`
    - (): The entity for which the SBOM file was generated.
  - `timestamp` (string date-time): The creation time of the SBOM.
- `MetadataAuthor` (object): An author of a CycloneDX SBOM.
  - An author of a CycloneDX SBOM.
  - `name` (string): The name of the author that generated the BOM file.
- `Property` (object): A name-value property of a component.
  - A name-value property of a component.
  - `name` (string): The name of the property.
  - `value` (string): The value of the property.

## The MetadataAuthor object

Schemas:
- `MetadataAuthor` (object): An author of a CycloneDX SBOM.
  - An author of a CycloneDX SBOM.
  - `name` (string): The name of the author that generated the BOM file.

## The LicenseComponent object

Schemas:
- `LicenseComponent` (object): A license that applies to a component.
  - A license that applies to a component.
  - `license` (object): The license of the component.
    - allOf:
      - `LicenseEntry`
    - (object): The license of the component.
- `LicenseEntry` (object): License details for a component.
  - License details for a component.
  - `id` (string): The license ID of the component.
  - `name` (string): The license name of the component.

## The Property object

Schemas:
- `Property` (object): A name-value property of a component.
  - A name-value property of a component.
  - `name` (string): The name of the property.
  - `value` (string): The value of the property.

## The LicenseEntry object

Schemas:
- `LicenseEntry` (object): License details for a component.
  - License details for a component.
  - `id` (string): The license ID of the component.
  - `name` (string): The license name of the component.
